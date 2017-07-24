# List of constraints for delete=restrict

**Base query:**

	SELECT * FROM INFORMATION_SCHEMA.REFERENTIAL_CONSTRAINTS
	WHERE DELETE_RULE = 'RESTRICT'

<table>
 <tr>
  <td><h3>Table</h3></td>
  <td><h3>Restricts Table</h3></td>
 </tr>
 <tr>
  <td>avatars</td>
  <td>login</td>
 </tr>
 <tr>
  <td>avatars</td>
  <td>avatar_list</td>
 </tr>
 <tr>
  <td>ban_revoke</td>
  <td>login</td>
 </tr>
 <tr>
  <td>ban_revoke</td>
  <td>ban</td>
 </tr>
 <tr>
  <td>ban</td>
  <td>login</td>
 </tr>
 <tr>
  <td>clan_membership</td>
  <td>login</td>
 </tr>
 <tr>
  <td>clan_membership</td>
  <td>clan</td>
 </tr>
 <tr>
  <td>game_player_stats</td>
  <td>login</td>
 </tr>
 <tr>
  <td>game_player_stats</td>
  <td>game_stats</td>
 </tr>
 <tr>
  <td>game_stats</td>
  <td>login</td>
 </tr>
 <tr>
  <td>game_stats</td>
  <td>game_featuredMods</td>
 </tr>
 <tr>
  <td>swiss_tournaments</td>
  <td>login</td>
 </tr>
 <tr>
  <td>teamkills</td>
  <td>login</td>
 </tr>
 <tr>
  <td>bugreports_status</td>
  <td>bugreports</td>
 </tr>
 <tr>
  <td>bugreports</td>
  <td>bugreports_targets</td>
 </tr>
 <tr>
  <td>tutorials</td>
  <td>tutorial_sections</td>
 </tr>
</table>