### Structure of AST

```
Node
+-- LeafNode
|   +-- EmptyListNode
|   +-- BooleanNode
|   +-- IdentifierNode
|   +-- CharacterNode
|   +-- StringNode
|   +-- NumberNode
|   +-- DotNode
+-- BranchNode
|   +-- ProgramNode
|   +-- VectorNode
|   +-- ListNode
|       +-- QuotationNode
|       +-- ProcedureCallNode
|       +-- LambdaExpressionNode
|       +-- FormalsNode
|       +-- ConditionalNode
|       +-- AssignmentNode
|       +-- IdentifierDefinitionNode
|       +-- CondNode
|       +-- CondClauseNode
|       +-- AndNode
|       +-- OrNode
|       +-- TestAndSequenceNode
|       +-- WhenNode
|       +-- UnlessNode
|       +-- LetNode
|       +-- LetBaseNode
|       |   +-- LetStarNode
|       |   +-- LetrecNode
|       |   +-- LetrecStarNode
|       +-- BindingsNode
|       +-- BindSpecNode
|       +-- BeginNode
|       +-- DoNode
|       +-- IterationBindingsNode
|       +-- TestAndDoResultNode
|       +-- IterationSpecNode
+-- IllegalNode
```