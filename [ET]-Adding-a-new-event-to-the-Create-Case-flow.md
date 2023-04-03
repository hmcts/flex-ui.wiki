`et/journeys/webCreateCase.ts` contains code for creating a case and running through a list of events. Available events are listed in `EVENT_OPTS` array at the top of the file.

To add support for a new one:

1. Run through the event in the browser normally with the network tab open (submit on the CYA page)
2. Look for the 201 POST request to "events"
3. Copy the payload JSON into a new file in the `et/resources` folder with the ID of the event (ie, `sendNotification.json`)
   - NOTE: If EnglandWales/Scotland events have different values, use `eventId.england.json` for EnglandWales and `eventId.scotland.json` for Scotland
4. Remove the event_token from the copied JSON
5. Add the event ID into `EVENT_OPTS` in `et/journeys/webCreateCase.ts`
6. Restart FlexUI and it should now appear in the submenu for selecting events

![image](https://user-images.githubusercontent.com/43950645/229563099-24d80642-c06e-4b03-b76a-e5d46f71f578.png)

![image](https://user-images.githubusercontent.com/43950645/229565000-2ac1b894-1a5a-402a-a053-ca3554e4cd2b.png)
