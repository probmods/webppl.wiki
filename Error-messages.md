## Common error messages (and what they might mean)

## Particularly unhelpful error messages

### Syntax errors

See [issue #124](/probmods/webppl/issues/124): Readable error messages for syntax errors

~~~~
/Users/mht/webppl/node_modules/esprima/esprima.js:5446
            throw e;
                  ^
Error: Line 167: Unexpected identifier
    at createError (/Users/mht/webppl/node_modules/esprima/esprima.js:2327:21)
    at unexpectedTokenError (/Users/mht/webppl/node_modules/esprima/esprima.js:2402:13)
    at throwUnexpectedToken (/Users/mht/webppl/node_modules/esprima/esprima.js:2407:15)
    at expect (/Users/mht/webppl/node_modules/esprima/esprima.js:2425:13)
    at parseConditionalExpression (/Users/mht/webppl/node_modules/esprima/esprima.js:3562:13)
    at parseAssignmentExpression (/Users/mht/webppl/node_modules/esprima/esprima.js:3727:16)
    at isolateCoverGrammar (/Users/mht/webppl/node_modules/esprima/esprima.js:2565:18)
    at parseConditionalExpression (/Users/mht/webppl/node_modules/esprima/esprima.js:3563:25)
    at parseAssignmentExpression (/Users/mht/webppl/node_modules/esprima/esprima.js:3727:16)
    at isolateCoverGrammar (/Users/mht/webppl/node_modules/esprima/esprima.js:2565:18)
    at parseVariableDeclaration (/Users/mht/webppl/node_modules/esprima/esprima.js:3872:20)
~~~~

Actual error: missing ":" (as part of a "x? y: z" chunk) on line 105