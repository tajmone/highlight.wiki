    Highlight v3.41

Some insights on Highlight's parser.

# Parser Workflow

In reponse to a help requrest, André Simon kindly added some useful comments on the parser workflow to [`codegenerator.h`][codegenerator.h] source:

```
Parser workflow (neglecting embedded syntax and other details):

This flow chart shows the method calls, starting in processRootState:

-> lineIndex=0
-> processRootState()
   -> state = getCurrentState()
      -> c = getInputChar()
         -> increase lineIndex
         -> if new line: matchRegex()
            -> cycle through all regexes of Syntaxreader:
               KEYWORD, COMMENT, IDENTIFIER, NUMBER, STRING, INTERPOLATION, 
               PREPROCESSOR, OPERATOR, NESTEDSECTIONS
            -> save position and length of a match for the current line
      -> is there a match at line[lineIndex]?
         -> YES: - token = match substring of line
                 - lineIndex = lineIndex + length of token
                 - call OnStateChange chunk if available
                 - state = state of the associated regex or OnStateChange return value
         -> NO:  - token=c
                 - state = STANDARD
    -> state is used to determine the next process* method to call. There
       are process methods for each state (ie processKeywordState, processNumberState).
       These methods open and close the delimiter tags in the output format, and most
       importantly decide when the state ends. They also limit the allowed state changes,
       like INTERPOLATION in STRING.
      
@author Andre Simon
```

These are a precious references to understand the parser's states and try to trackdown unexpected behaviors in custom syntax definitions.


[codegenerator.h]: https://github.com/andre-simon/highlight/blob/0c97568/src/include/codegenerator.h#L110 "View the original source file"

[help requrest]: https://github.com/andre-simon/highlight/pull/44#issuecomment-355744773 "View the original Issue #44 thread that lead to the creation of the flowchart"