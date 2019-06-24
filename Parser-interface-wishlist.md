```csharp
interface ISLangDocument
{
    void Initialize(TextBuffer buffer, Path filepath);

    IList<SLang.Token> AllTokens(); // tokens directly produced by tokenizer (lexer)
    IList<SLang.Token> ResolvedTokens(); // tokens after semantic analysis, identifiers should have resolved type
    IList<SLang.Declaration> GetASTNode(); // link to top of compilation

    IList<ErrorDescription> GetErrors();
}

interface Parser
{
    //HashSet<Path, ISLangDocument> documentTable;

    void Initialize(params ISLangDocument[] documents);
    ISLangDocument GetDocument(Path filepath);
    void UpdateDocument(Path filepath);
    void DeleteDocument(Path filepath);
    void PerformAnalysis(); // runs parser and semantic analysis for all documents
    IList<ISLangDocument> ListDocuments();
    bool HasDocument(Path filepath);

}

enum ErrorType
{
    Error, Warning, Suggestion
}

class ErrorDescription
{
    ErrorType type;
    string code;
    string shortMessage;
    string longMessage;
    Span span;
}
```

Resolving: semantic additions should result in list of identifiers with information of their type
e.g. type UnitDeclaration, type MemberFunction, MemberField, Unresolved

Outliner
ASTNode interface with unified children access
All elements with body that can be collapsed should have bodySpan and viewSpan

proposed additional store for blocks:
```csharp
class Block()
{
    Span span;
    IList<Block> children;
}
```
and thus each Document has `IList<Block> blocks;`


Current bugs of lexer
strings infinite loop if not complete fix
last token before EOF has span non including last symbol

```csharp
class SLangReference
{
    int line; int column;
    Path filepath;
    SLang.Declaration linkedObject;
}
```

code navigation:
```csharp
IList<SLangReference> findReferences(SLang.Declaration declaration);
SLangReference findDefinition(SLang.Declation declaration); // parser should provider access to table of all symbols, fully qualified
``` 
also ability for getting fully-qualified names list in given location
