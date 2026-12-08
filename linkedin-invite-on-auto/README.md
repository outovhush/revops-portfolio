## Solution Summary
If there is new MQL validated by SDR send it a LinkedIn connection request on behalf of select stakeholder accounts. Sound simple, reality is a bit more complicated. The real-life solution levarages make.com for orchestration and connects to multiple GTM tools.

#### Contrains:
- CRM internal enrichment tool falls short in 50% cases - many MQL's are missing their Linkedin porfiles at MQL - added Clay wenhook for waterfall LinkedIn profile enrichment.
- CRM does not support web-hooks on the given plan - implemented event polling at the orchestration level.  
- Leads become MQL automatically and need a human review to validate their sales status - implement operational DB and waiting period.

### Rep and deal source performance

#### W1 - Poll MQL event from HS and save in ODB
<img src="https://github.com/outovhush/revops-portfolio/blob/main//linkedin-invite-on-auto/1-HubSpot_poll-ODB_save.png" width=67% height=67%>

#### W2 - Poll MQL event from HS and save in ODB
<img src="https://github.com/outovhush/revops-portfolio/blob/main//linkedin-invite-on-auto/2-Delay-ODB_read-Phantom_Li_invite.png" width=67% height=67%>

