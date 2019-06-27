1. INITIAL_ADD_MANAGER
2. GET_GROUPS
3 GET_ONLINE_USERS	
4. GETUSERLIST	
5. ENABLE_READONLY	
6. ENABLE_TRADING	
7. CHANGE_MASTER_PASSWORD	
8. CHANGE_INVESTOR_PASSWORD	
9. ADD_USER_TRADE_ACCOUNT	
10. GETUSERLIST_SNAP	
11. GETUSERS_SNAP_BYFILTER	
12. CHANGE_GROUP	
13. CHANGE_LEVERAGE	
14. MAKE_DEPOIST_BALANCE	
15. MAKE_DEPOIST_CREDIT	
16. MAKE_WITHDRAW_BALANCE	
17. MAKE_WITHDRAW_CREDIT	
18. GET_SYMBOL_SUMMARY	
19. GET_EXPOSURE	
20. GET_CLOSED_ALL	
21. GET_OPENED_ALL	
22. UPDATE_PROFILE_MANAGER_STATUS	
23. MAKE_OPEN_TRADE	
24. MAKE_CLOSE_TRADE	

http://178.238.234.59:17002/MT4ManagerAPI/ INITIAL_ADD_MANAGER
{
    "ManagerID": 1007628,
    "CreatedBy": 0,
    "Manager_Index": 0,
    "oStatus": 1,
    "Password": "iex1001",
    "ServerConfig": "104.238.185.38:443",
    "ServerCODE": "DEMO",
    "oDemo": 0
}
http://178.238.234.59:17002/MT4ManagerAPI/ADD_USER_TRADE_ACCOUNT
{
	"personalInfo":
	{
		"First":"Bruce",
		"Last":"Liu",
		"ProfilePic":"abc.jpg",
		"Comment":"ac"
	}
	"contactInfo":
	{
		"Email":"bruce_dl@yahoo.com",
		"Phone":"1234",
		"Website_URL":"www.168.com",
		"Email_Verify":0,
		"Phone_Verify":0
	}
	"addrInfo":
	{
		"Address1":"Hubei",
		"Address2":"Hubei",
		"City":"ShangHai",
		"State":"Hubei",
		"Country":"China",
		"ZipCode":"200000"
	}
	"Group":"IXE_ilexex01",
	"Leverage":10,
	"Agent_Code":0,
	"ManagerIndex":108
},
http://178.238.234.59:17002/MT4ManagerAPI/MAKE_DEPOIST_BALANCE?Account=9142888&Amount=100&Comment="hiii"&ManagerIndex=108
{
    "ADM_MSG": null,
    "Balance": 0,
    "Credit": 0,
    "ERR_MSG": "Not enough rights",
    "Equity": 0,
    "FreeMargin": 0,
    "MT4Accont": 1,
    "Margin": 0,
    "Ticket": 0
}