## Dyno Card Custom visuals
Dyno Card Custom visuals contains the packages that includes code for rendering Surface Card & Pump Card based on Provided data

![dynocardgraph2](https://user-images.githubusercontent.com/25495180/38477924-91c95010-3b83-11e8-865f-2bcb4aa0ff0c.jpg)


## Import Dyno Card custom visuals
1. Select the ellipses from the bottom of the Visualizations pane.

![power-bi1](https://user-images.githubusercontent.com/25495180/38477315-ea864004-3b7f-11e8-8c46-85ab2cd15609.png)

2. From the drop-down, select Import from file

![pbi-custom-visuals-import2](https://user-images.githubusercontent.com/25495180/38477386-4a33d91c-3b80-11e8-98a6-c5993e0536fd.png)

 3. **Caution: Import Custom visual** -- dialog box will appear. Click Import to confirm
![pbi_caution](https://user-images.githubusercontent.com/25495180/38477562-4b008506-3b81-11e8-8c29-b158e65f77f0.jpg)

 4. From the Open file menu navigate to _iot-edge-dynocard/dynoCardVisuals/dist/_, select the _dynoCardVisuals.pbiviz_ file and then select Open. The icon for Dyno Card custom visual will be added to the bottom of Visualizations pane and is now available for use 

![pbi04](https://user-images.githubusercontent.com/25495180/38477578-659f564e-3b81-11e8-8af7-f307a4697c3c.jpg)

## Create Data Set
To Render Dyno Card graph (Surface Card & Pump Card) we require below Data:

![dataset01](https://user-images.githubusercontent.com/25495180/38516315-dbc4c72c-3c04-11e8-956f-ffab052dd2a0.jpg)

**Pump ID:** Pump ID represents unique Pump

**Event ID:** When an anomaly is detected, an event and details are pulled._Event ID_ uniquely identify an event.

**Card Header ID**: Card Header Includes summary information for a Surface Card or a Pump Card. _Card Header ID_ uniquely identify unique card summary information.
**Card Type:** Card Type indicates whether the information is for Surface Card or for Pump Card. 
* S = Surface Card
* P = Pump Card

**EPOC Date:** Time of the anomaly which is stored in Unix timestamp format (Also known as Unix epoch time which is the the number of seconds that have elapsed since January 1, 1970) in Card Header Table.

**Card ID:** Unique for each Card Information. To Render the graph Data MUST order by Card ID

**Position:** Polished rod position as the pumping unit moves through stroke cycle

**Load:** The measured the load on the top rod (Polished Rod) for a Position  


## Query to populate the Data:
Here is the SQL query to populate the data set
![query](https://user-images.githubusercontent.com/25495180/38516371-fc92e7fe-3c04-11e8-820b-98d671a8f11e.jpg)

`SELECT	dynoCard.PU_ID as Pump_ID, eventDetails.ED_ID as Event_ID, cardDetail.CH_ID as CardHeader_ID, cardHeader.CH_CARD_TYPE as Card_Type, cardHeader.CH_EPOC_DATE as EPOC_DATE, cardDetail.CD_ID as Card_ID, cardDetail.CD_POSITION as Postion,  cardDetail.CD_LOAD as Load `
			`FROM  ACTIVE.CARD_DETAIL cardDetail`
			`JOIN [ACTIVE].[CARD_HEADER] cardHeader`
				`ON cardHeader.CH_ID = cardDetail.CH_ID`
			`JOIN  ACTIVE.DYNO_CARD dynoCard `
				`ON dynoCard.DC_ID=cardHeader.DC_ID`
			`JOIN ACTIVE.EVENT_DETAIL eventDetails`
				`ON dynoCard.DC_ID = eventDetails.DC_ID`
`ORDER BY Card_ID`

## Data Set Mapping with Dyno Card Visuals:
Select the Dyno card Custom Visuals and map the imported data accordingly

![data mapping](https://user-images.githubusercontent.com/25495180/38517095-db5b41a6-3c06-11e8-99df-66e17052f37a.jpg)