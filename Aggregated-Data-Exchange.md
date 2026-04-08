Limitations:

1- It's not possible to edit an ADEX without assign credentials, for this reason is necessary set credentials to create or update ADEX sync rule
2 - ADEX run failed for datasets, dataElementGroups, etc. The unique models working and enabled are indicators, program indicators and data elements

Scenario to test using play 2.41.6 as origin and play 2.42.3 as destination

1 - In 2.41.6 replicate the user tQSUE8azWFG with all aggregated data exchange authorities

2 - Run analytics 

3 - In 2.42.3 import the next metadata with dataset and data elements with necessary codes 

[adex-play-destination.json](https://github.com/user-attachments/files/23446179/adex-play-destination.json)

4 - Execute Metadata sync against play 2.41.6 using replicated new user credentials

5 - Create a new ADEX instance with url https://play.im.dhis2.org/stable-2-42-3

<img width="1905" height="935" alt="Screenshot 2025-11-05 at 16 25 29" src="https://github.com/user-attachments/assets/ee5e3a89-d666-48fb-872f-447996a1b718" />

6 - Create a ADEX events sync rule

<img width="960" height="447" alt="Screenshot 2025-11-05 at 16 26 23" src="https://github.com/user-attachments/assets/89f848d0-5c2d-4daf-8824-808e331653c5" />

Select Sierra Leone org unit

<img width="1916" height="892" alt="Screenshot 2025-11-05 at 16 26 54" src="https://github.com/user-attachments/assets/52ca4fed-75a5-4c6f-83fd-185537f796fb" />

Select doses program indicators: BCG doses, Measles doses, Yellow fever doses

<img width="1915" height="893" alt="Screenshot 2025-11-05 at 16 27 36" src="https://github.com/user-attachments/assets/2d76aad7-2dda-4014-ae02-7ac0952e25b0" />

Select this year period

<img width="1918" height="894" alt="Screenshot 2025-11-05 at 16 27 58" src="https://github.com/user-attachments/assets/9fc89278-ca94-47b4-ba0d-dd5f9933886f" />

Select monthly aggregation 

<img width="1916" height="894" alt="Screenshot 2025-11-05 at 16 28 28" src="https://github.com/user-attachments/assets/47c64c2d-ec32-473c-b077-8d52c472cbe5" />

Select ADEX instance 

<img width="961" height="449" alt="Screenshot 2025-11-05 at 16 29 09" src="https://github.com/user-attachments/assets/67eabaac-2314-41d2-8c3e-7204ee44a993" />

Set credentials

<img width="958" height="448" alt="Screenshot 2025-11-05 at 16 29 39" src="https://github.com/user-attachments/assets/a76a6423-5cb0-4f89-ac33-e856ddbc39f0" />

Save

7 - Create a ADEX aggregated sync rule

<img width="961" height="448" alt="Screenshot 2025-11-05 at 16 31 39" src="https://github.com/user-attachments/assets/b0cf4cbc-d68d-4bec-832a-57d9ac164f9b" />

Select data element: Accute Flaccid Paralysis (Deaths < 5 yrs)

<img width="961" height="472" alt="Screenshot 2025-11-05 at 16 33 13" src="https://github.com/user-attachments/assets/3094af1f-4235-491a-ba15-802467196166" />

Select indicator: ANC 2 Coverage

<img width="1911" height="897" alt="Screenshot 2025-11-05 at 16 33 49" src="https://github.com/user-attachments/assets/114bb265-4c4d-427f-9de8-0b7f6b54d8c1" />

Select Sierra Leone org unit
<img width="959" height="475" alt="Screenshot 2025-11-05 at 16 34 18" src="https://github.com/user-attachments/assets/dcbd79c1-1c13-4e5c-a848-de4637fc44e5" />

Select this year period

<img width="960" height="447" alt="Screenshot 2025-11-05 at 16 34 39" src="https://github.com/user-attachments/assets/575a97b4-71f6-4f2c-abac-d36529db06ac" />

Select monthly aggregation 

<img width="1912" height="892" alt="Screenshot 2025-11-05 at 16 35 02" src="https://github.com/user-attachments/assets/3de44ffa-1039-46e5-bbe6-4ed8c56c3bc9" />

Select ADEX instance 

<img width="1912" height="945" alt="Screenshot 2025-11-05 at 16 35 18" src="https://github.com/user-attachments/assets/97826abc-5cf3-4ec4-8f93-5b8c98b48328" />

Set credentials

<img width="1918" height="939" alt="Screenshot 2025-11-05 at 16 35 41" src="https://github.com/user-attachments/assets/5d5c7fcc-b520-428c-8eb9-f42c055fadc8" />

Save

After execute these program rules, the result in play 2.43.3 should be:

<img width="959" height="472" alt="Screenshot 2025-11-05 at 16 37 00" src="https://github.com/user-attachments/assets/b4d99590-1c69-4ab8-979c-6466cba408cb" />

