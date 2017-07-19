<a name="Language-Definition"></a>

# Language Definition[¶](#Language-Definition)

<a name="Syntax"></a>

## Syntax[¶](#Syntax)

<table>

<tbody>

<tr>

<td>specification  
</td>

<td>( [modelDefs](ModelDefs.md)  
| [cnectDefs](CnectDefs.md)  
| [chanDefs](ChanDefs.md)  
| [typeDefs](TypeDefs.md)  
| [constDefs](ConstDefs.md)  
| [funcDefs](FuncDefs.md)  
| [procDefs](ProcDefs.md)  
| [stautDef](StautDef.md)  
) *  
</td>

</tr>

</tbody>

</table>

<a name="Semantics"></a>

## Semantics[¶](#Semantics)

A specification contains zero or more definitions.  
A [Model Definition](ModelDefs.md) is needed to step a TorXakis model.  
A [Model Definition](ModelDefs.md) and [Connection Definition](CnectDefs.md) are minimally needed to test a SUT or simulate a system using a TorXakis model.