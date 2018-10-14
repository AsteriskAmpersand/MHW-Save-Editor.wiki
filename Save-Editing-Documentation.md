# General Save Structure  
## General Remarks  
The save is blowfish encrypted, the key is "xieZjoe#P2134-3zmaghgpqoe0z8$3azeq".
The save stores its own checksum. The Checksum is SHA1 from position 64 to the end.
The save stores the steam id of the player's account. To load someone else's save you need to edit the steam ID to yours.
## Structure

<table>
  <tr>
    <th><span style="font-weight:bold">Field</span></th>
    <th><span style="font-weight:bold">Datatype</span></th>
    <th><span style="font-weight:bold">Size (Bytes)</span></th>
  </tr>
  <tr>
    <td>Header</td>
    <td></td>
    <td>64</td>
  </tr>
  <tr>
    <td colspan="3">
     <details><p>..*.. HeaderSectionLink
<table>
  <tr>
    <td>Signature<br></td>
    <td>Int32</td>
    <td>4</td>
  </tr>
  <tr>
    <td>Unknown</td>
    <td></td>
    <td>8</td>
  </tr>
  <tr>
    <td>FileHash</td>
    <td>SHA1 Hash</td>
    <td>20</td>
  </tr>
  <tr>
    <td>DataSize</td>
    <td>Int64</td>
    <td>8</td>
  </tr>
  <tr>
    <td>SteamId</td>
    <td>Int64</td>
    <td>8</td>
  </tr>
  <tr>
    <td>Unknown</td>
    <td></td>
    <td>16</td>
  </tr>
</table>
</p></details>
  </tr>
  <tr>
    <td>Indices</td>
    <td></td>
    <td>32</td>
  </tr>
  <tr>
    <td colspan="3">
     <details><p>..*.. IndexSectionLink
<table>
  <tr>
    <td>Controls Offset<br></td>
    <td>Int64</td>
    <td>8</td>
  </tr>
  <tr>
    <td>Options Offset<br></td>
    <td>Int64</td>
    <td>8</td>
  </tr>
  <tr>
    <td>Unknown Offset<br></td>
    <td>Int64</td>
    <td>8</td>
  </tr>
  <tr>
    <td>Saveslots Offset<br></td>
    <td>Int64</td>
    <td>8</td>
  </tr>
</table>
</p></details>
  </tr>
  <tr>
    <td>Controls</td>
    <td></td>
    <td>3145728<br></td>
  </tr>
  <tr>
    <td colspan="3">
     ..*.. ControlsTable
  </tr>
  <tr>
    <td>Options</td>
    <td></td>
    <td>1024</td>
  </tr>
  <tr>
    <td colspan="3">
     <details><p>..*.. OptionsSectionLink
<table>
  <tr>
    <td>Unknown<br></td>
    <td>Int64</td>
    <td>8</td>
  </tr>
   <tr>
    <td>Sound Device Output<br></td>
    <td>Byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Dynamic Range<br></td>
    <td>Byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>3d Audio<br></td>
    <td>Byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Voice Volume<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>BGM Volume<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Sound Effect Volume<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Unknown<br></td>
    <td></td>
    <td>2</td>
  </tr> 
  <tr>
    <td>Text Language<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Voice Language<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Subtitles<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Voice Language B<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Voice Chat<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Subtitles Text Size<br></td>
    <td>byte</td>
    <td>1</td>
  </tr> 
  <tr>
    <td>Hud Help Text Size<br></td>
    <td>byte</td>
    <td>1</td>
  </tr>  
  <tr>
    <td>Confirmation Button<br></td>
    <td>byte</td>
    <td>1</td>
  </tr>  
  <tr>
    <td>Unknown<br></td>
    <td></td>
    <td>16</td>
  </tr>  
  <tr>
    <td>DLC Table<br></td>
    <td></td>
    <td>512</td>
  </tr>     
	<td colspan="3">
	<details><p>Entries
		<table>
		  <tr>
			<td>DLC ID<br></td>
			<td>Int16</td>
			<td>2</td>
		  </tr>     
		</table>
	</p></details>
  <tr>
    <td>Unknown<br></td>
    <td></td>
    <td>456</td>
  </tr>   
</table>
</p></details>
  </tr>
  <tr>
    <td>Unknown</td>
    <td></td>
    <td>56</td>
  </tr>
  <tr>
    <td colspan="3"></td>
  </tr>
  <tr>
    <td>Save Slots</td>
    <td></td>
    <td>6291456</td>
  </tr>
  <tr>
    <td colspan="3">
     ..*.. SaveSlotsTable
  </tr>
</table>