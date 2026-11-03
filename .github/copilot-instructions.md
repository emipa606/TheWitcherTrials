# GitHub Copilot Instructions for The Witcher Trials (Continued)

Welcome to the GitHub Copilot instructions for The Witcher Trials (Continued), a RimWorld mod that allows players to research and perform ancient Witcher trials on their pawns.

## Mod Overview and Purpose

The Witcher Trials (Continued) is an update of the original Imojas mod. The mod adds support for Community Edition and introduces a new medallion. It also includes a patch by Darkstar for a Medieval playthrough using the Apotechary mod. The mod allows players to research and perform three trials:

1. **The Trial of the Grasses**: Manipulates the body with herbs, toxins, and poisons, primarily affecting the nervous system.
2. **The Trial of the Dreams**: Mutates the eyes, hormones, and bone marrow.
3. **The Trial of the Elders**: Uncovers forgotten practices performed on witchers.

## Key Features and Systems

### Trials
- **The Trial of the Grasses**: Affects the nervous system.
- **The Trial of the Dreams**: Mutates the eyes, hormones, and bone marrow.
- **The Trial of the Elders**: Unveils forgotten practices and requires specific ingredients and tools.

### Research
- Players can research each trial individually, with sequential operations.
- Each trial requires specific ingredients and tools, such as white hair and witcher swords.

### Artwork and Textures
- New artwork by Delta and updated sword textures by Schwarzneg Arnolder.
- Original artwork by ib2grh8.

## Coding Patterns and Conventions

### C# Implementation
- The mod is implemented using C#.
- Key C# files and their purposes:
  - `DamageModExtension.cs`: Contains the `DamageModExtension` type.
  - `RecipeSurgery_Elders.cs`: Contains the `RecipeSurgery_Elders` type with the `ApplyOnPawn` method.
  - `GlobalVars.cs`: Contains the `GlobalVars` type.
  - `HediffDefOf.cs`: Contains the `HediffDefOf` type.
  - `HarmonyPatches.cs`: Contains the `HarmonyPatches` type with methods like `CreateRecipes`, `Transpiler1`, and the constructor.

### XML Integration
- The mod uses XML for defining various elements such as damage, hand positions, hediffs, recipes, and research projects.
- Key XML files and their purposes:
  - `DamageDefs.xml`: Defines damage and tool capacity.
  - `HandPositions.xml`: Defines hand positions.
  - `HediffDefs.xml`: Defines hediffs.
  - `RecipeDefs.xml`: Defines recipes.
  - `ResearchDefs.xml`: Defines research projects and tabs.

## Harmony Patching

The mod uses Harmony for patching vanilla RimWorld code to integrate new features. Key aspects of Harmony patching in the mod include:

- **CreateRecipes**: A method to create new recipes.
- **Transpiler1**: A transpiler to modify existing code.

## Suggestions for Copilot

When using GitHub Copilot to assist with The Witcher Trials (Continued), consider the following suggestions:

1. **Understand the Mod's Purpose and Features**: Familiarize yourself with the trials, research, and other features of the mod to ensure that any generated code aligns with the mod's design.
2. **Follow Coding Patterns**: Adhere to the coding patterns and conventions used in the mod, such as the structure of C# files and XML definitions.
3. **Utilize Harmony for Patching**: When generating patches, ensure they are integrated with Harmony to maintain compatibility with vanilla RimWorld code.
4. **Test Thoroughly**: After generating code, thoroughly test it within the mod to ensure it functions as expected and does not cause conflicts or errors.
5. **Refer to Documentation**: Consult the mod's documentation and any existing code to understand specific implementations and requirements.

Feel free to reach out to the mod's community or developers for further assistance or clarification on any specific aspects of the mod.

Happy coding!

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

