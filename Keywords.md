Newlines, spaces and tabs all are converted down to the same token, so any program can be written on a single line without using an explicit separator like a semicolon. This simplicity does cause some issues in parsing leading to a few features not being possible to implement due to ambiguity, but it isn't too much of an issue.

# Keywords
zsp will recognize the following keywords,  
`if`, `loop`, `break`, `return`, `for`, `load`,`else`  
the following operators:  
`<`,`<=`, `>`,`>=`,`==`,`!=`, `&&`, `||`, `!`, `/` , `+`, `-`, `*`, `^`,
and the following tokens:  
`(`, `)`, `{`, `}`, `//`, `:`, `=`, `[`, `]`,  
and the following separators:  
` `, `;`, `\n`, ``(end of file)