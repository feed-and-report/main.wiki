Can there be a way to focus the future on stops (both pickups and drop offs) and pounds collected (in the major categories) and have everything else be tied-in as a third-party "app"?

Here are the major features beyond the routes and poundage core features so far.

* **Agency reports:** Make the agency report a stand-alone form using Google sheets or some other form building software. 
  * The difficult part is there is a report that combines the agency data with the poundage collected data.
  * **TTD:** Ask Katie if they still use that combo report. If yes, see if there is a way to combine the report using two different data sources. 
  * Link to Issue: https://github.com/feed-and-report/main/issues/9 
* **People / CRM feature:** There is a desire to add more fields to the People content type. We should consider removing all but the mandatory user fields from the app and sync users with a CRM. 
  * **TTD:** Get feedback on what the goals of the additional fields are and research CRMs or email management that could achieve the same goal. Connect two services with API.
  * Link to issue: https://github.com/feed-and-report/main/issues/1
* **Fleet maintenance:** There is a desire to track more information about individual trucks. Maybe there is a way to use Automatic or other service like that to do the tracking.
  * **TTD:** Get information on the trucks in the fleet and see if there is a product that works for those trucks. 
  * Link to issue: https://github.com/feed-and-report/main/issues/10
* **Notifications:** We certainly need to move email to SendGrid or other similar service. However, it is worth the effort to see if something like customer.io might be a better solution and have integration with Twillo for texting as well as email for more regular communication. The notifications feature might be the biggest part of the update. More thought and energy needs to be given.
  * **TTD:** Spec out the notifications that need to be sent and would be nice to be sent. 
  * Link to Notifications label: https://github.com/feed-and-report/main/issues?q=is%3Aissue+is%3Aopen+label%3Anotifications

--- vv Still brewing ideas vv ---
* **Volunteer Login:** We've discussed removing login for volunteers. There is always an issue with some volunteers when it comes to logging in. There is no info that needs to be 'protected' behind a login.
  * **TTD:**: Research examples of a login-less user experience and think of some major cons to the feature.

 

