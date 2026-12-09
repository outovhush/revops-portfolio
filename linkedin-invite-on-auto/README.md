## Summary
Once there is new validated MQL send it a LinkedIn connection request on behalf of select stakeholder accounts. It sounds simple, but the reality is a bit more nuanced. The real-life solution leverages make.com for workflow orchestration and connection to multiple GTM tools.

#### Contrains and work-arounds:
- CRM internal enrichment tool falls short in 50% cases and many MQL's are missing their LinkedIn profiles at MQL - added Clay waterfall enrichment via a web-hook.
- CRM does not support web-hooks on the given plan - implemented scheduled event polling at the script level plus operational database (ODB) for interim storage.  
- Leads that become MQL automatically would need a human review to validate their sales statuses - implemented review waiting period before send.

### Two scheduled make.com scanarios connect to ODB and provide customizable delay to allow for lead status review in the CRM.
#### W1 - Poll MQL event from HS and save in ODB
<img src="https://github.com/outovhush/revops-portfolio/blob/main//linkedin-invite-on-auto/1-HubSpot_poll-ODB_save.jpg" width=67% height=67%>

#### W2 - Read ODB, run checks and execute sending the invites
<img src="https://github.com/outovhush/revops-portfolio/blob/main//linkedin-invite-on-auto/2-Delay-ODB_read-Phantom_Li_invite.jpg" width=67% height=67%>

