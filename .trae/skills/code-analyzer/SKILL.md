---
name: "code-analyzer"
description: "Analyzes existing codebase to generate coding standards and best practices. Invoke when user wants to establish coding guidelines based on existing code or improve code quality."
---

# Code Analyzer Skill

## Purpose

This skill analyzes the existing codebase to generate comprehensive coding standards and best practices. It examines code structure, naming conventions, formatting, and other coding patterns to create a consistent set of guidelines for the project.

## How It Works

1. **Code Analysis**: The skill reads key files from the codebase to understand existing coding patterns
2. **Pattern Identification**: It identifies common patterns, conventions, and best practices used in the code
3. **Standard Generation**: Based on the analysis, it generates a comprehensive coding standards document
4. **Recommendation**: Provides specific recommendations for improving code quality and consistency

## Analysis Scope

The skill analyzes the following aspects of the codebase:

- **Naming Conventions**: Class names, method names, variable names
- **Code Formatting**: Indentation, spacing, line length
- **Import Structure**: Import order and organization
- **Comment Style**: Comment placement and content
- **Type Hinting**: Usage of type annotations
- **Error Handling**: Exception handling patterns
- **Code Structure**: Module organization and file structure

## Usage

To use this skill, simply invoke it when you want to:

- Establish coding guidelines for a new project based on existing code
- Ensure consistency across a codebase
- Improve code quality and maintainability
- Onboard new team members with clear coding standards

## Example Output

The skill will generate a coding standards document that includes:

1. **General Principles**: Core coding philosophy and principles
2. **Naming Conventions**: Specific rules for naming classes, methods, variables, etc.
3. **Code Formatting**: Guidelines for indentation, spacing, and layout
4. **Import Structure**: Rules for organizing imports
5. **Commenting**: Standards for code comments and documentation
6. **Type Hinting**: Best practices for type annotations
7. **Error Handling**: Recommended approaches for exception handling
8. **File Structure**: Guidelines for organizing project files and modules

## Benefits

- **Consistency**: Ensures all code follows the same standards
- **Readability**: Improves code readability and maintainability
- **Onboarding**: Helps new team members quickly adapt to the codebase
- **Quality**: Promotes best practices and reduces errors
- **Efficiency**: Saves time by providing clear guidelines for code development

## Limitations

- The skill analyzes only the existing codebase and may not capture all best practices
- It may not address project-specific requirements beyond what is present in the code
- Manual review and adjustment of the generated standards may be necessary

## Next Steps

After generating the coding standards, consider:

1. Reviewing and refining the standards to fit project-specific needs
2. Implementing automated tools (like linters) to enforce the standards
3. Creating documentation to share the standards with the team
4. Regularly updating the standards as the codebase evolves