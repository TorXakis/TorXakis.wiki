<a name="Language-Definition"></a>

# Language Definition[¶](#Language-Definition)

<a name="Syntax"></a>

## Syntax[¶](#Syntax)

<table>

<tbody>

<tr>

<td>specification  
</td>

<td>( [modelDefs](ModelDefs.html)  
| [cnectDefs](CnectDefs.html)  
| [chanDefs](ChanDefs.html)  
| [typeDefs](TypeDefs.html)  
| [constDefs](ConstDefs.html)  
| [funcDefs](FuncDefs.html)  
| [procDefs](ProcDefs.html)  
| [stautDef](StautDef.html)  
) *  
</td>

</tr>

</tbody>

</table>

<a name="Semantics"></a>

## Semantics[¶](#Semantics)

A specification contains zero or more definitions.  
A [Model Definition](ModelDefs.html) is needed to step a TorXakis model.  
A [Model Definition](ModelDefs.html) and [Connection Definition](CnectDefs.html) are minimally needed to test a SUT or simulate a system using a TorXakis model.