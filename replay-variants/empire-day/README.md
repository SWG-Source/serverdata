# Empire Day and Remembrance Day rescue rewards

SWG-949 · GU-17.0-005 · [Server rules](https://cekisswg.atlassian.net/browse/SWG-947) · [Matching client](https://cekisswg.atlassian.net/browse/SWG-948)

These optional files have no effect in this directory. For a replay build, start from the original quest lists and English summaries. Use one row for both server and client. Overlay the contents of that row’s directory at each asset root, preserving relative paths. The files are identical for both sides. Never stack selections. Restore the prior files when switching years. Leave packed archives intact.

| GameServer empiredayYear | Directory | After the seventh rescue |
|---|---|---|
| 2009 | 2009 | Keep the original server lists and use the packed client lists. Omit the two SWG-948 loose poster lists. The English titles, descriptions and completion summaries switch to the com-number or autograph. |
| 2010, 2011 or omitted when enabled | 2010-2011 | One Mara Jade poster for Imperial or Wedge Antilles poster for Rebel. The client's SWG-948 lists already match. |
| all | all | One faction poster plus the corresponding keepsake. The English summary mentions only the poster. Check both reward entries. |

The affected quest names are recovery_quest_imperial_number and recovery_quest_rebel_autograph. For 2009, ensure the original server lists still resolve after a rebuild. Their Git blob prefixes are e6d7c93a and 32b53f4d respectively. The selector controls grants independently of these static files.
