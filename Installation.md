## Sources installation

1. Create a directory called Projects for cloning the repositories
2. Clone SAGE repository into Projects directory
3. Clone LibInclude repository into Projects directory
4. Create an assign "LibInclude:" that point to the LibInclude directory

**Example of an arboresence**

    Work:
    |_ Projects
       |_ SAGE
       |_ LibInclude


**Add in your user-startup**

assign LibInclude: "Work:Projects/LibInclude"
