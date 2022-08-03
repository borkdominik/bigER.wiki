All project issues are tracked in the [Issue Tracker](https://github.com/borkdominik/bigER/issues) and organized in the [Project Board](https://github.com/borkdominik/bigER/projects?type=new).

Filters:
- [Open issues](https://github.com/borkdominik/bigER/issues?q=is%3Aopen+is%3Aissue)
- [Closed issues](https://github.com/borkdominik/bigER/issues?q=is%3Aissue+is%3Aclosed)

## Worklow

The image below describes how issues are managed and their transitions to other states.

![Issue Workflow](https://www.plantuml.com/plantuml/png/JO-_Ri8m4CRtUueReL9KbJ524LAxjI9IrOqo6EU0A_OvoZcal7sTf25izlT7l_is6aqJM-y0qYiIbZK9vlXX3kHo3Ea7kwSzPiNaRAb3Lcq9fefzmVNQdWDRAWeOOYcUr1pjcUm53pSCdL03ISkIzHhao8sdAYLsvViUlmML8heUghY8jvgMQAH2puuq1g6XMk0d_P2DOt5RVk5_kMfhnxQ_vHbPhiPnbLvTa8X7_WMOWJt-BR2SC9-eHfLFGhJG9S3ePGFgojIb6FlQaIU968rUzBvwzRXwJ0-xLv2iaICqB-pL6VvuFi26f6gz-mC0)

<!-- 
@startuml
state Open : Label: open
[*] -> Open : New issue
state c1 <<choice>>
Open -> c1 : check by owner
c1 --> Confirmed : [OK] \n set labels (type) and milestone
c1 -> Rejected : [NOT OK] \n duplicate / invalid / wont fix
Confirmed --> Doing : \n set assignee(s)
Doing --> Review : implement tasks
state c2 <<choice>>
Review -> c2
c2 --> Done : [OK] \n
c2 -> Doing : [NOT OK] \n
@enduml
-->


## Issue Templates

Use the provided issue templates to file new issues and fill out the relevant information.

-- TODO --


## Labels

Labels are used to classify issues based on the following categories.

### Status

The status describes the current state of the issue. 

- 📛 Open
- 💡 Ready
- 🚧 In Progress
- 📝 Review
- ✅ Done

Type:
- ✨ Feature
- 📚 Documentation
- 

