* Organization.cs
* Global.asax

###Organization类

<table>
   <tr>
      <td>成员类型</td>
      <td>名称</td>
      <td>备注</td>
   </tr>
   <tr>
      <td>成员变量</td>
      <td>State state</td>
      <td>状态</td>
   </tr>
   <tr>
      <td>成员变量</td>
      <td>DataTable structure</td>
      <td>架构表</td>
   </tr>
   <tr>
      <td>静态属性</td>
      <td>Organization Current</td>
      <td>返回Application中的org字段即当前组织实例</td>
   </tr>
   <tr>
      <td>成员函数</td>
      <td>GetGroupColor(int)</td>
      <td>int组序号，返回日历中的颜色</td>
   </tr>
   <tr>
      <td>成员函数</td>
      <td>GetGroupName(int)</td>
      <td>int组序号，返回组名</td>
   </tr>
   <tr>
      <td>成员函数</td>
      <td>GetJobName(int)</td>
      <td>int职务序号，返回工作名称</td>
   </tr>
</table>

###State结构

<table style="border-collapse:collapse;border:none;" border="1" cellspacing="0" cellpadding="0">
	<tbody>
		<tr>
			<td width="207" valign="top" style="border:1pt solid windowtext;background-color:transparent;">
				<p>
					<span><span>成员类型</span></span>
				</p>
			</td>
			<td width="530" valign="top" style="background-color:transparent;">
				<p>
					<span><span>名称</span></span>
				</p>
			</td>
			<td width="369" valign="top" style="background-color:transparent;">
				<p>
					<span><span>备注</span></span>
				</p>
			</td>
		</tr>
		<tr>
			<td width="207" valign="top" style="background-color:transparent;">
				<p>
					<span><span>成员变量</span></span>
				</p>
			</td>
			<td width="530" valign="top" style="background-color:transparent;">
				<p>
					<span><span>string seniorOne</span></span>
				</p>
				<p>
					<span><span>string seniorTwo</span></span>
				</p>
				<p>
					<span><span>string structureCurrent</span></span>
				</p>
				<p>
					<span><span>int eventCurrent</span></span>
				</p>
			</td>
			<td width="369" valign="top" style="background-color:transparent;">
				<p>
					<span><span>当前高一的届数</span></span>
				</p>
				<p>
					<span><span>当前高二的届数</span></span>
				</p>
				<p>
					<span><span>当前使用哪一届的架构</span></span>
				</p>
				<p>
					<span><span>正在筹备的活动：</span></span><span><span>0-</span></span><span><span>游园会，</span></span><span><span>1-</span></span><span><span>十大</span></span>
				</p>
				<p>
					<span><span>均以每年二月十五日和八月一日零点为界</span></span>
				</p>
			</td>
		</tr>
		<tr>
			<td width="207" valign="top" style="background-color:transparent;">
				<p>
					<span><span>构造函数</span></span>
				</p>
			</td>
			<td width="530" valign="top" style="background-color:transparent;">
				<p>
					<span><span>State(DateTime)</span></span>
				</p>
			</td>
			<td width="369" valign="top" style="background-color:transparent;">
				<p>
					<span><span>接受一个参数（当前时间）返回一个状态实例</span></span>
				</p>
			</td>
		</tr>
	</tbody>
</table>