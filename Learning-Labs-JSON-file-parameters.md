|Parameter   | Description |
----------------------------
| labID      | Identifying name string. Must match the folder in which the lab resides; cannot contain spaces.|	
| title      | Lab title. |
| slug       | Brief summary of what the lab teaches. |
| time       | Number of minutes required to complete the lab. |
| byod*      | true: Enables the blue "How To Setup Your Own Computer" banner on the lab. |
|            | false: Disables the banner. |
| files      | List of files that comprise the lab. |
| tags       | Defines the tags for the lab that will appear in the Learning Labs Tags list. |
| redirectTo | Defines the labId for client-side redirect of one Lab to a new Lab URL. |	
| related    | Labs related to the current lab. The labId and title must be defined for each related lab.|
| authors    | Name and email address of the lab author.|
| active     | true: The lab is available on the Learning Labs site.|
|            | false: The lab is disabled and not visible.|
|moduleOnly  | true: The lab is available on the Learning Labs site. |
|            | false: The lab is disabled and not visible. |


* Note: You must also ensure that there is a byod.html file in the lab folder. When there is no byod.html file, then the system displays a yellow banner that says you must be at an event or Cisco Live! in order to complete the Lab.
