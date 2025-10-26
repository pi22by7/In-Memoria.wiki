# Walkthrough: Adding a New Language

This guide provides a step-by-step walkthrough for adding support for a new programming language to In Memoria's Rust core. This is a significant contribution and requires familiarity with both Rust and `tree-sitter`.

## Prerequisites

1.  **Rust Environment**: Ensure you have a working Rust development environment (Rust 1.70+).
2.  **Tree-sitter Grammar**: Find a `tree-sitter` grammar for the language you want to add. You can find many on GitHub or create your own.
3.  **Familiarity with the Codebase**: You should be familiar with the concepts in the [[Rust Core]] and [[TypeScript Application]] wiki pages.

--- 

## Step 1: Add the Tree-sitter Grammar

First, you need to add the `tree-sitter` grammar for your new language as a dependency in the Rust core.

1.  **Edit `rust-core/Cargo.toml`**: Add the `tree-sitter-<language>` crate to the `[dependencies]` section. For example, to add `tree-sitter-ruby`:

    ```toml
    # In rust-core/Cargo.toml

    [dependencies]
    # ... existing dependencies
    tree-sitter-ruby = "0.20.0" 
    ```

2.  **Find the Language Function**: The `tree-sitter` crate provides a function that returns the language parser. You need to find its exact name. It is usually `tree_sitter_<language>::language`.

--- 

## Step 2: Integrate the Parser in `ParserManager`

Next, integrate the new grammar into the `ParserManager` so it can be used for parsing.

*   **File to Edit**: `rust-core/src/parsing/manager.rs`

1.  **Import the Language**: Add a `use` statement at the top of the file to import the language function from the new crate.

    ```rust
    // In rust-core/src/parsing/manager.rs
    use tree_sitter_ruby::LANGUAGE as tree_sitter_ruby;
    ```

2.  **Add to `initialize_parsers`**: Add a new block to the `initialize_parsers` method to create and configure a parser for the new language.

    ```rust
    // In rust-core/src/parsing/manager.rs, inside initialize_parsers

    // Ruby parser
    let mut ruby_parser = Parser::new();
    ruby_parser.set_language(&tree_sitter_ruby.into()).map_err(...)?.unwrap();
    self.parsers.insert("ruby".to_string(), ruby_parser);
    ```

3.  **Add to `get_tree_sitter_language`**: Add a match arm to return the language object.

    ```rust
    // In rust-core/src/parsing/manager.rs, inside get_tree_sitter_language
    pub fn get_tree_sitter_language(&self, language: &str) -> Result<Language, ParseError> {
        match language {
            // ... existing languages
            "ruby" => Ok(tree_sitter_ruby.into()),
            _ => Err(...),
        }
    }
    ```

--- 

## Step 3: Create a New Extractor

Now, you need to create an extractor that knows how to traverse the AST of the new language and create `SemanticConcept`s.

1.  **Create the File**: Create a new file in `rust-core/src/extractors/`, for example, `ruby.rs`.

2.  **Define the Extractor Struct**: Create a struct for your new extractor.

    ```rust
    // In rust-core/src/extractors/ruby.rs
    use crate::types::{SemanticConcept, LineRange, ParseError};
    use crate::parsing::NameExtractor;
    use std::collections::HashMap;
    use tree_sitter::Node;

    pub struct RubyExtractor;

    impl RubyExtractor {
        pub fn new() -> Self { Self }

        // ... extraction logic will go here
    }
    ```

3.  **Implement `extract_concepts`**: This is the core of the extractor. You need to write the logic to walk the AST and identify nodes that correspond to semantic concepts. You will need to consult the `node-types.json` file from the `tree-sitter` grammar repository to know which node kinds to look for (e.g., `class`, `method`, `singleton_method`).

    ```rust
    // In rust-core/src/extractors/ruby.rs
    impl RubyExtractor {
        // ... new()

        pub fn extract_concepts(&self, node: Node<'_>, file_path: &str, content: &str, concepts: &mut Vec<SemanticConcept>) -> Result<(), ParseError> {
            match node.kind() {
                "class" => {
                    if let Some(concept) = self.extract_concept_from_node(node, file_path, content, "class")? {
                        concepts.push(concept);
                    }
                }
                "method" | "singleton_method" => {
                    if let Some(concept) = self.extract_concept_from_node(node, file_path, content, "function")? {
                        concepts.push(concept);
                    }
                }
                // ... other node kinds for variables, modules, etc.
                _ => {}
            }
            Ok(())
        }

        // Helper function to create the concept
        fn extract_concept_from_node(...) -> Result<Option<SemanticConcept>, ParseError> {
            // Use NameExtractor to get the name
            let name = NameExtractor::extract_name_from_node(node, content)?;
            if name.is_empty() { return Ok(None); }

            Ok(Some(SemanticConcept { ... }))
        }
    }
    ```

4.  **Add to `mod.rs`**: Export your new extractor from `rust-core/src/extractors/mod.rs`.

    ```rust
    // In rust-core/src/extractors/mod.rs
    pub mod ruby;
    pub use ruby::*;
    ```

--- 

## Step 4: Integrate the Extractor in `SemanticAnalyzer`

Finally, tell the `SemanticAnalyzer` to use your new extractor for the new language.

*   **File to Edit**: `rust-core/src/analysis/semantic.rs`

1.  **Import the Extractor**: Add a `use` statement for your new extractor.

    ```rust
    // In rust-core/src/analysis/semantic.rs
    use crate::extractors::*;
    ```

2.  **Add to `parse_file_with_language`**: Add a new match arm for your language that uses your extractor.

    ```rust
    // In rust-core/src/analysis/semantic.rs, inside parse_file_with_language
    async fn parse_file_with_language(...) -> Result<Vec<SemanticConcept>, ParseError> {
        // ...
        match language {
            // ... existing languages
            "ruby" => {
                let extractor = RubyExtractor::new();
                self.walk_and_extract(tree.root_node(), file_path, content, &extractor, &mut concepts)?;
            }
            _ => { ... }
        }
        Ok(concepts)
    }
    ```

3.  **Add to `detect_languages`**: Add the file extension for your language to the language detection logic.

    ```rust
    // In rust-core/src/analysis/semantic.rs, inside detect_languages
    let language = match extension.to_lowercase().as_str() {
        // ... existing extensions
        "rb" => Some("ruby"),
        _ => None,
    };
    ```

4.  **Add to `AnalysisConfig`**: Add the file extension to the list of supported extensions.

    *   **File to Edit**: `rust-core/src/types/config.rs`

    ```rust
    // In rust-core/src/types/config.rs
    impl Default for AnalysisConfig {
        fn default() -> Self {
            Self {
                // ...
                supported_extensions: vec![
                    "ts", "tsx", ..., "sql", "rb" // <-- Add it here
                ],
            }
        }
    }
    ```

--- 

## Step 5: Build and Test

1.  **Build the Rust Core**:
    ```bash
    npm run build:rust
    ```

2.  **Run Tests**: Create a new test file in the `lang_tests/` directory with some sample code in your new language. You can look at the existing files for examples.

3.  **Add a dedicated test**: It's good practice to add a new test case in `rust-core/src/analysis/semantic.rs` inside the `tests` module to specifically test your new language extractor.

4.  **Run the full test suite**:
    ```bash
    npm test
    ```

Once all tests pass, your new language is successfully integrated into In Memoria's analysis engine!
