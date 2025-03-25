This guide will help you quickly get up and running with parsing and visualizing ontology files using our tool.

## Quick Start Guide

Follow these steps to start using the Ontol DSL Parser:

1. **Install the Parser**: Make sure you have Python 3.9 or higher installed. Then, install the parser via PyPi:

   ```bash
   pip install ontol
   ```

2. **Verify Installation**: Confirm that the installation was successful by checking the version:

   ```bash
   ontol --version
   ```

3. **Write Your First File**: Use any editor to create your first `set_theory.ontol` file:

   ```plain_text
   types:
   set: 'Set', ''
   element: 'Element', ''

   hierarchy:
   elem_set_rel: element aggregation set, { leftChar: '*' }
   ```

5. **Parse Your First File**: Use the command below to parse an `.ontol` file and generate JSON and PlantUML outputs:

   ```bash
   ontol set_theory.ontol
   ```

## Detailed Usage Instructions

### Parsing Files

To parse an `.ontol` file, execute the following command. This will create a JSON representation and a PlantUML diagram:

```bash
ontol path/to/yourfile.ontol
```

### Watch Mode

If you want the parser to automatically re-parse a file whenever it changes, use the watch mode:

```bash
ontol path/to/yourfile.ontol --watch
```

### Debug Mode

Enable debug mode to retranslate the output back to the `.ontol` file. This is useful for verifying parsing accuracy:

```bash
ontol path/to/yourfile.ontol --debug
```

### Output Formats

The parser generates several output formats:

-  **JSON File**: A JSON file with the same basename as the `.ontol` file.
-  **PlantUML File**: A `.puml` file for visual representation.
-  **PNG Image**: A PNG image rendered from the PlantUML file.

These outputs provide both human-readable and machine-readable formats for further processing or visualization.