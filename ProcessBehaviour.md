<a name="ProcessBehaviour"></a>

# ProcessBehaviour[¶](#ProcessBehaviour)

<a name="Syntax"></a>

## Syntax[¶](#Syntax)

<table>

<tbody>

<tr>

<td>processBehaviour  
</td>

<td>  processBehaviour "[>>>](Enable_Operator.html)" processBehaviour  
| processBehaviour "[>>>](Enable_Operator.html)" "ACCEPT" ("?" [varDecl](VarDecl.html) | "!" [valExpr](ValExpr.html) )* IN processBehaviour NI  
| processBehaviour "[[>>](Disable_Operator.html)" processBehaviour  
| processBehaviour "[[><](Interrupt_Operator.html)" processBehaviour  
| processBehaviour "[||](Synchronized_Operator.html)" processBehaviour  
| processBehaviour "[|||](Parallel_Operator.html)" processBehaviour  
| [processBehavioursSynchronizedOnChannels](Synchronized_Channels_Operator.html)  
| processBehaviour "[##](Choice_Operator.html)" processBehaviour  
| [condition](Condition.html) "[=>>](Guard_Operator.html)" processBehaviour  
| [communications](Communications.html) ("[>->](Sequence_Operator.html)" processBehaviour)?  
| [STOP](STOP.html)  
| [procCall](ProcCall.html)  
| [letProcessBehaviour](LET.html)  
| [hideChannelsInProcessBehaviour](HIDE.html)  
| "(" processBehaviour ")"  
</td>

</tr>

</tbody>

</table>

<a name="Semantics"></a>

## Semantics[¶](#Semantics)

<a name="Examples"></a>

## Examples[¶](#Examples)