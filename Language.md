## Concrete syntax

_spec_ ::= **`module`** _qualName_ [ `[` ( _name_`,` )+ `]` ] _import_* _paragraph_*

_import_ ::= **`open`** _qualName_ [ `[` ( _qualName_`,` )+ `]` ] [ **`as`** _name_ ]

_paragraph_ ::= _sigDecl_ | _factDecl_ | _funDecl_ | _predDecl_ | _assertDecl_ | _cmd_

_sigDecl_ ::= [ **`var`** ] [ **`abstract`** ] [ _mult_ ] **`sig`** ( _name_`,` )+ [ _sigExt_ ] `{` (_varDecl_`,` )* `}` [ _block_ ]

_sigExt_ ::= **`extends`** _qualName_ | **`in`** _qualName_ [ `+` _qualName_ ]*

_mult_ ::= **`lone`** | **`some`** | **`one`**

_decl_ ::= [ **`disj`** ] ( _name_`,` )+ `:` [ **`disj`** ] _expr_

_varDecl_ ::= [ **`var`** ] _decl_

_factDecl_ ::= **`fact`** [ _name_ ] _block_

_assertDecl_ ::= **`assert`** [ _name_ ] _block_

_funDecl_ ::= **`fun`** _name_ [ `[` ( _decl_`,` )* `]` ] `:` _expr_ `{` _expr_ `}`

_predDecl_ ::= **`pred`** _name_ [ `[` ( _decl_`,` )* `]` ] _block_

_expr_ ::= _const_ | _qualName_ | `@`_name_ | **`this`** | _unOp_ _expr_ | _expr_ _binOp_ _expr_ | _expr_ _arrowOp_ _expr_ 
   | _expr_ `[` ( _expr_`,` )* `]` | _expr_ [ `!` | **`not`** ] _compareOp_ _expr_ | _expr_ ( `=>` | **`implies`** ) _expr_ **`else`** _expr_ 
   | _quant_ ( _decl_`,` )+ _blockOrBar_ | `(` _expr_ `)` | _block_ | `{` ( _decl_`,` )+ _blockOrBar_ `}` | _expr_`'`

_const_ ::= **`none`** | **`univ`** | **`iden`**

_unOp_ ::= `!` | **`not`** | **`no`** | _mult_ | **`set`** | `~` | `*` | `^` 
   | **`eventually`** | **`always`** | **`after`** | **`once`** | **`historically`** | **`before`**

_binOp_ ::= `||` | **`or`** | `&&` | **`and`** | `<=>` | **`iff`** | `=>` | **`implies`** | `&` | `+` | `-` | `++` | `<:` | `:>` | `.` | **`until`** | **`releases`** | **`since`** | **`triggered`**

_arrowOp_ ::= [ _mult_ | **`set`** ] `->` [ _mult_ | **`set`** ]

_compareOp_ ::= **`in`** | `=` 

_letDecl_ ::= _name_ `=` _expr_

_block_ ::= `{` _expr_* `}`

_blockOrBar_ ::= _block_ | `|` _expr_

_quant_ ::= **`all`** | **`no`** | _mult_

_cmd_ ::= [ **`check`** | **`run`** ] [ _name_ ] ( _qualName_ | _block_ ) [ _scope_ ] [ _expected_ ]

_scope_ ::= **`for`** _number_ [ **`but`** ( _typeScope_`,` )+ ] | **`for`** ( _typeScope_`,` )+

_typeScope_ ::= [ **`exactly`** ] _typeNumber_ ( _qualName_ | **`Time`** ) 

_typeNumber_ ::= _number_ | _number_`..`_number_

_expected_ ::= **`expect`** _number_

_qualName_ ::= [ **`this`**`/` ] ( _name_`/` )* _name_
