<a name="ProcessBehaviour"></a>

# ProcessBehaviour[¶](#ProcessBehaviour)

<a name="Syntax"></a>

## Syntax[¶](#Syntax)

<table>

<tbody>

<tr>

<td>processBehaviour  
</td>

<td>  processBehaviour "[>>>](Enable_Operator.md)" processBehaviour  
| processBehaviour "[>>>](Enable_Operator.md)" "ACCEPT" ("?" [varDecl](VarDecl.md) | "!" [valExpr](ValExpr.md) )* IN processBehaviour NI  
| processBehaviour "[[>>](Disable_Operator.md)" processBehaviour  
| processBehaviour "[[><](Interrupt_Operator.md)" processBehaviour  
| processBehaviour "[||](Synchronized_Operator.md)" processBehaviour  
| processBehaviour "[|||](Parallel_Operator.md)" processBehaviour  
| [processBehavioursSynchronizedOnChannels](Synchronized_Channels_Operator.md)  
| processBehaviour "[##](Choice_Operator.md)" processBehaviour  
| [condition](Condition.md) "[=>>](Guard_Operator.md)" processBehaviour  
| [communications](Communications.md) ("[>->](Sequence_Operator.md)" processBehaviour)?  
| [STOP](STOP.md)  
| [procCall](ProcCall.md)  
| [letProcessBehaviour](LET.md)  
| [hideChannelsInProcessBehaviour](HIDE.md)  
| "(" processBehaviour ")"  
</td>

</tr>

</tbody>

</table>

<a name="Semantics"></a>

## Semantics[¶](#Semantics)

<a name="Examples"></a>

## Examples[¶](#Examples)