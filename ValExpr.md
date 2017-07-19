<a name="Value-Expression"></a>

# Value Expression[¶](#Value-Expression)

<a name="Syntax"></a>

## Syntax[¶](#Syntax)

<table>

<tbody>

<tr>

<td>valExpr  
</td>

<td>  [letValExpr](LetValExpr.md)  
| [iteValExpr](IteValExpr.md)  
| [valExpr](ValExpr.md)? operator [valExpr](ValExpr.md)  
| [valExpr](ValExpr.md) "::" typeName  
| constName  
| varName  
| funcName "(" neValExprList? ")"  
| constructorName ("(" neValExprList ")")?  
| Integer  
| String  
| "REGEX" "(" RegexVal ")"  
| "(" [valExpr](ValExpr.md) ")"  
| "ERROR" String  
</td>

</tr>

<tr>

<td>operator  
</td>

<td>todo  
</td>

</tr>

<tr>

<td>neValExprList  
</td>

<td>[valExpr](ValExpr.md) ("," [valExpr](ValExpr.md))*  
</td>

</tr>

<tr>

<td>typeName  
</td>

<td>[CapsId](CapsId.md)  
</td>

</tr>

<tr>

<td>constName  
</td>

<td>[SmallId](SmallId.md)  
</td>

</tr>

<tr>

<td>varName  
</td>

<td>[SmallId](SmallId.md)  
</td>

</tr>

<tr>

<td>funcName  
</td>

<td>[SmallId](SmallId.md)  
</td>

</tr>

</tbody>

</table>

<a name="Semantics"></a>

## Semantics[¶](#Semantics)

<a name="Reference-to-Function"></a>

### Reference to Function.[¶](#Reference-to-Function)

The reference points to either a predefined function name,  
a function name implicitly defined by a type definition,  
or the function name of a user defined function.

Include types?