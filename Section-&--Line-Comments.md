The **Section** and **Line** comments are a pair comment to be used as a group. The line comment is designed to draw a line between parts of the code so that you can read the code with ease. Then section comment combines the line comment with a *one line comment* [ like `// something` ] to title the sections. Take this code as an example:

```TypeScript
// Loading the File 
function LoadFile ( ) {
   ...
}

// Storing the File
function StoreFile ( ) {
   ...
}
```

You can comment this code like this:

```TypeScript
//
// ─── FILE LOADER ──────────────────────────────────────────────────────
//

    function LoadFile ( ) {
        ...
    } 

//
// ─── FILE STORER ──────────────────────────────────────────────────────
//

    function StoreFile ( ) {
        ...
    }

// ──────────────────────────────────────────────────────────────────────
```

In a large file [ [like this](https://github.com/karyfoundation/comment/blob/master/Core/UI.ts) ], this system makes the code much more clear and readable

***
###### NOTE
Please notice the empty lines above and under the function comment as well as the `one` level indentation of the codes
inside the sections
***
