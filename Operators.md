## Operators
> **Status: Planned.** The operator set for the planned query languages ([SQL](SQL), [XQL](XQL)); not implemented. (The expression language used in templates today, in `Silo.Expressions`, supports only `+`, `??`, member access, indexing, function calls and literals.)

| Operation | Arity | Left Operand | Right Operand | Category | Signature |
| :--- | :--- | :--- | :--- | :--- | :--- |
| sizeof | Unary | Any | - | Type Introspection | sizeof(Any) |
| typeof | Unary | Any | - | Type Introspection | typeof(Any) |
| kindof | Unary | Any | - | Type Introspection | kindof(Any) |
| nameof | Unary | Any | - | Type Introspection | nameof(Any) |
| Coalesce | Binary | Any | Logical | Null Handling | Coalesce(Any, Logical) |
| Equality | Binary | Any | Logical | Comparison | Equality(Any, Logical) |
| ExactEquality | Binary | Any | Logical | Comparison | ExactEquality(Any, Logical) |
| Cast | Binary | Any | Logical | Type Conversion | Cast(Any, Logical) |
| Coalesce | Binary | Any | Scalar | Null Handling | Coalesce(Any, Scalar) |
| Equality | Binary | Any | Scalar | Comparison | Equality(Any, Scalar) |
| ExactEquality | Binary | Any | Scalar | Comparison | ExactEquality(Any, Scalar) |
| Cast | Binary | Any | Scalar | Type Conversion | Cast(Any, Scalar) |
| In | Binary | Any | Tuple | Membership & Search | In(Any, Tuple) |
| Coalesce | Binary | Any | Tuple | Null Handling | Coalesce(Any, Tuple) |
| Equality | Binary | Any | Tuple | Comparison | Equality(Any, Tuple) |
| ExactEquality | Binary | Any | Tuple | Comparison | ExactEquality(Any, Tuple) |
| Cast | Binary | Any | Tuple | Type Conversion | Cast(Any, Tuple) |
| In | Binary | Any | List | Membership & Search | In(Any, List) |
| Prepend | Binary | Any | List | Array & Sequence | Prepend(Any, List) |
| Append | Binary | Any | List | Array & Sequence | Append(Any, List) |
| Coalesce | Binary | Any | List | Null Handling | Coalesce(Any, List) |
| Equality | Binary | Any | List | Comparison | Equality(Any, List) |
| In | Binary | Any | Table | Membership & Search | In(Any, Table) |
| Lookup | Binary | Any | Table | Membership & Search | Lookup(Any, Table) |
| Coalesce | Binary | Any | Table | Null Handling | Coalesce(Any, Table) |
| Equality | Binary | Any | Table | Comparison | Equality(Any, Table) |
| In | Binary | Any | Set | Membership & Search | In(Any, Set) |
| Contains | Binary | Any | Set | Membership & Search | Contains(Any, Set) |
| Insert | Binary | Any | Set | Collection Modification | Insert(Any, Set) |
| Remove | Binary | Any | Set | Collection Modification | Remove(Any, Set) |
| Coalesce | Binary | Any | Set | Null Handling | Coalesce(Any, Set) |
| GetField | Binary | Any | Object | Field Access | GetField(Any, Object) |
| HasField | Binary | Any | Object | Field Access | HasField(Any, Object) |
| Coalesce | Binary | Any | Object | Null Handling | Coalesce(Any, Object) |
| Equality | Binary | Any | Object | Comparison | Equality(Any, Object) |
| LogicalNot | Unary | Logical | - | Boolean Logic | LogicalNot(Logical) |
| LogicalAnd | Binary | Logical | Logical | Boolean Logic | LogicalAnd(Logical, Logical) |
| LogicalOr | Binary | Logical | Logical | Boolean Logic | LogicalOr(Logical, Logical) |
| BitwiseAnd | Binary | Logical | Scalar | Bitwise | BitwiseAnd(Logical, Scalar) |
| BitwiseOr | Binary | Logical | Scalar | Bitwise | BitwiseOr(Logical, Scalar) |
| NumMultiply | Binary | Logical | Scalar | Arithmetic | NumMultiply(Logical, Scalar) |
| Cast | Binary | Logical | Scalar | Type Conversion | Cast(Logical, Scalar) |
| Equality | Binary | Logical | Scalar | Comparison | Equality(Logical, Scalar) |
| Filter | Binary | Logical | Tuple | Filtering & Selection | Filter(Logical, Tuple) |
| Mask | Binary | Logical | Tuple | Filtering & Selection | Mask(Logical, Tuple) |
| Select | Binary | Logical | Tuple | Filtering & Selection | Select(Logical, Tuple) |
| Subscript | Binary | Logical | Tuple | Indexing & Access | Subscript(Logical, Tuple) |
| Filter | Binary | Logical | List | Filtering & Selection | Filter(Logical, List) |
| Mask | Binary | Logical | List | Filtering & Selection | Mask(Logical, List) |
| Subscript | Binary | Logical | List | Indexing & Access | Subscript(Logical, List) |
| Select | Binary | Logical | List | Filtering & Selection | Select(Logical, List) |
| Filter | Binary | Logical | Table | Filtering & Selection | Filter(Logical, Table) |
| Where | Binary | Logical | Table | Filtering & Selection | Where(Logical, Table) |
| Select | Binary | Logical | Table | Filtering & Selection | Select(Logical, Table) |
| Subscript | Binary | Logical | Table | Indexing & Access | Subscript(Logical, Table) |
| Filter | Binary | Logical | Set | Filtering & Selection | Filter(Logical, Set) |
| Select | Binary | Logical | Set | Filtering & Selection | Select(Logical, Set) |
| Filter | Binary | Logical | Object | Filtering & Selection | Filter(Logical, Object) |
| Select | Binary | Logical | Object | Filtering & Selection | Select(Logical, Object) |
| Where | Binary | Logical | Object | Filtering & Selection | Where(Logical, Object) |
| BitwiseNot | Unary | Scalar | - | Bitwise | BitwiseNot(Scalar) |
| BitwiseAnd | Binary | Scalar | Logical | Bitwise | BitwiseAnd(Scalar, Logical) |
| BitwiseOr | Binary | Scalar | Logical | Bitwise | BitwiseOr(Scalar, Logical) |
| NumMultiply | Binary | Scalar | Logical | Arithmetic | NumMultiply(Scalar, Logical) |
| Cast | Binary | Scalar | Logical | Type Conversion | Cast(Scalar, Logical) |
| Equality | Binary | Scalar | Logical | Comparison | Equality(Scalar, Logical) |
| NumAdd | Binary | Scalar | Scalar | Arithmetic | NumAdd(Scalar, Scalar) |
| NumSub | Binary | Scalar | Scalar | Arithmetic | NumSub(Scalar, Scalar) |
| NumMultiply | Binary | Scalar | Scalar | Arithmetic | NumMultiply(Scalar, Scalar) |
| NumDivide | Binary | Scalar | Scalar | Arithmetic | NumDivide(Scalar, Scalar) |
| NumIntDivide | Binary | Scalar | Scalar | Arithmetic | NumIntDivide(Scalar, Scalar) |
| NumModulo | Binary | Scalar | Scalar | Arithmetic | NumModulo(Scalar, Scalar) |
| BitwiseAnd | Binary | Scalar | Scalar | Bitwise | BitwiseAnd(Scalar, Scalar) |
| BitwiseOr | Binary | Scalar | Scalar | Bitwise | BitwiseOr(Scalar, Scalar) |
| NumExponent | Binary | Scalar | Scalar | Arithmetic | NumExponent(Scalar, Scalar) |
| NumRoot | Binary | Scalar | Scalar | Arithmetic | NumRoot(Scalar, Scalar) |
| Subscript | Binary | Scalar | Tuple | Indexing & Access | Subscript(Scalar, Tuple) |
| Repeat | Binary | Scalar | Tuple | Shaping & Generation | Repeat(Scalar, Tuple) |
| Scale | Binary | Scalar | Tuple | Arithmetic / Shaping | Scale(Scalar, Tuple) |
| Broadcast | Binary | Scalar | Tuple | Shaping & Broadcasting | Broadcast(Scalar, Tuple) |
| In | Binary | Scalar | Tuple | Membership & Search | In(Scalar, Tuple) |
| Subscript | Binary | Scalar | List | Indexing & Access | Subscript(Scalar, List) |
| Take | Binary | Scalar | List | Indexing & Slicing | Take(Scalar, List) |
| Drop | Binary | Scalar | List | Indexing & Slicing | Drop(Scalar, List) |
| Repeat | Binary | Scalar | List | Shaping & Generation | Repeat(Scalar, List) |
| Scale | Binary | Scalar | List | Arithmetic / Shaping | Scale(Scalar, List) |
| In | Binary | Scalar | List | Membership & Search | In(Scalar, List) |
| Subscript | Binary | Scalar | Table | Indexing & Access | Subscript(Scalar, Table) |
| Take | Binary | Scalar | Table | Indexing & Slicing | Take(Scalar, Table) |
| Drop | Binary | Scalar | Table | Indexing & Slicing | Drop(Scalar, Table) |
| Limit | Binary | Scalar | Table | Slicing & Pagination | Limit(Scalar, Table) |
| Scale | Binary | Scalar | Table | Arithmetic / Shaping | Scale(Scalar, Table) |
| In | Binary | Scalar | Set | Membership & Search | In(Scalar, Set) |
| Contains | Binary | Scalar | Set | Membership & Search | Contains(Scalar, Set) |
| Take | Binary | Scalar | Set | Indexing & Slicing | Take(Scalar, Set) |
| Drop | Binary | Scalar | Set | Indexing & Slicing | Drop(Scalar, Set) |
| Subscript | Binary | Scalar | Object | Indexing & Access | Subscript(Scalar, Object) |
| Field | Binary | Scalar | Object | Field Access | Field(Scalar, Object) |
| Scale | Binary | Scalar | Object | Arithmetic / Shaping | Scale(Scalar, Object) |
| Promote | Unary | Tuple | - | Structural / Coercion | Promote(Tuple) |
| Explode | Unary | Tuple | - | Structural / Unnesting | Explode(Tuple) |
| Subscript | Binary | Tuple | Logical | Indexing & Access | Subscript(Tuple, Logical) |
| Field | Binary | Tuple | Logical | Field Access | Field(Tuple, Logical) |
| Subscript | Binary | Tuple | Scalar | Indexing & Access | Subscript(Tuple, Scalar) |
| Slice | Binary | Tuple | Scalar | Indexing & Access | Slice(Tuple, Scalar) |
| Repeat | Binary | Tuple | Scalar | Shaping & Generation | Repeat(Tuple, Scalar) |
| Scale | Binary | Tuple | Scalar | Arithmetic / Shaping | Scale(Tuple, Scalar) |
| Field | Binary | Tuple | Scalar | Field Access | Field(Tuple, Scalar) |
| Coalesce | Binary | Tuple | Tuple | Null Handling | Coalesce(Tuple, Tuple) |
| Equality | Binary | Tuple | Tuple | Comparison | Equality(Tuple, Tuple) |
| Relativity | Binary | Tuple | Tuple | Comparison | Relativity(Tuple, Tuple) |
| ExactEquality | Binary | Tuple | Tuple | Comparison | ExactEquality(Tuple, Tuple) |
| ExactRelativity | Binary | Tuple | Tuple | Comparison | ExactRelativity(Tuple, Tuple) |
| Concat | Binary | Tuple | List | Array & Sequence | Concat(Tuple, List) |
| Append | Binary | Tuple | List | Array & Sequence | Append(Tuple, List) |
| Paired | Binary | Tuple | List | Sequence Pairing | Paired(Tuple, List) |
| Lookup | Binary | Tuple | List | Membership & Search | Lookup(Tuple, List) |
| Subscript | Binary | Tuple | List | Indexing & Access | Subscript(Tuple, List) |
| InsertRow | Binary | Tuple | Table | Table & Structural | InsertRow(Tuple, Table) |
| Append | Binary | Tuple | Table | Table & Structural | Append(Tuple, Table) |
