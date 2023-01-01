Personal notes related to this project...

* Can the desktop/frame packages load a `type="module` esm script from HTML?
    * No, at least not if they try to do node_modules imports like `import("react")`. The renderer esm loader doesn't seem to resolve into node_modules.