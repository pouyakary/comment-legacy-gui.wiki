**Separator Comment** is a tricky one. This comment is used when you have many lines of code following by each other and you want to group them in their tasks. Look at this example which actually is [line 80...102](https://github.com/karyfoundation/comment/blob/master/Core/UI.ts) of Comment IV's UI.ts file:

```TypeScript
// • • • • •	
    try {
        FreeGlobalErrorStorage( );
        HideTheKaryHorse( );
        UpdateGlobalInputVariables( );
        UpdateCommentChars( );
    } catch ( err ) {
        return 1;
    }
			
// • • • • •
var commentString = GenerateComment( );
			
// • • • • •
if ( doneSuccessfully ) {
    var result = document.createElement( 'pre' );
    result.className = CommentBoxStyleClassName;
    result.innerHTML = commentString;
    AppendElementToMainView( result );
}

// • • • • •
FadeResultViews( );
```

***
###### NOTE
In languages that does not support UTF-8 characters change the separator comment from `•` to `-`.
***

