<a name="Process-Call"></a>

# Process Call[¶](#Process-Call)

<a name="Syntax"></a>

## Syntax[¶](#Syntax)

<table>

<tbody>

<tr>

<td>procCall  
</td>

<td>procName "[" neChannelNameList? "]" "(" neValExprList? ")"  
</td>

</tr>

<tr>

<td>neChannelNameList  
</td>

<td>channelName ("," channelName)*  
</td>

</tr>

<tr>

<td>neValExprList  
</td>

<td>[valExpr](ValExpr.html) ("," [valExpr](ValExpr.html))*  
</td>

</tr>

<tr>

<td>procName  
</td>

<td>[SmallId](SmallId.html)  
</td>

</tr>

<tr>

<td>channelName  
</td>

<td>[CapsId](CapsId.html)  
</td>

</tr>

</tbody>

</table>

<a name="Semantics"></a>

## Semantics[¶](#Semantics)

Call a user defined process, defined with [PROCDEF](ProcDefs.html).  
Channel name must refer to a predefined channel name.