Rather than create an all encompassing product at the beginning. The development plan for this project is to start with 1 core feature (one time payments), and add new products over time. This way, early adopters can add new features when they're ready, and new customers will have the option to pick and choose from what's available when they sign up and there will always be an option to purchase new features in the future.

MVP (features)
- Start with water utility companies with relatively low numbers of customers.
- Ideally ones that have never worked with a BSP before.
- Just provide a one time payments portal to start. No bill history, documents, etc.
- Only portal to begin with. No direct API access, no widgets. URL would be something like www.{merchantName}.mockBSP.com
- Merchant is still responsible for maintaining all their own data.
- Credit card payments only. While I expect the mock BSP's merchant acquirer to handle card and check payments alike, online check payments have a much different behind the scenes money movement flow. Therefore it's preferred to start with cards and expand to other payment types in the future.

MVP (infrastructure)
- Start with a multi tenant server and DB. This is primarily to have something simple that can get off the ground quickly. It will be ideal to move to a serverless architecture before it becomes necessary, but the additional overhead may not be worth while out the gate.
- Monitoring will be important to know when we need to update to more resilient architecture. More details below.

MVP (monitoring)
- The expectations is that depending on the merchant, we would see the majority of traffic around payment due dates. If a merchant has all their uses submit payments on the same day then we would expect to see low traffic throughout the month and it would quickly ramp up the week before payments are due.
- We can also expect to see spikes in user activity around the first, middle, and end of the month (common paydays).

Expanding the types of merchants to target (somewhat ordered list)
- Other utility type companies (electric, gas, municipal internet, etc.)
- Insurance (start with one type like auto and add more over time)
- Health care/hospitals
- Mortgages
* note that before expanding to some merchant types, it will be necessary to handle check payments first. 

Future architecture plans
- As mentioned above, the expectations is that we would see spikes around different times of the month and relatively low traffic on other days. Also even on spike days we would expect long periods of inactivity followed by bursts of traffic.

Future enhancements (no particular order)
- API access for merchants that still want to use the service, but want to keep the customers within their portal.
- Widgets for merchants that still want to use the service, want to keep the customers within their portal, but don't want to create an experience from scratch.
- Managed credential experience. Mock BSP would handle all bill data, documents, history, etc.
- Pay by phone (automated and human aided).
- Migration strategy for when a merchant wants the mock BSP to handle all the consumer data for them.
- Migration strategy for when a merchant is moving away from a different BSP.
- API access for merchants that still want to use the service, but want to keep the customers within their portal.
- Widgets for merchants that still want to use the service, want to keep the customers within their portal, but don't want to create an experience from scratch.
- Handling multiple merchant acquirers. Both for redundancy and also to hopefully avoid rate hikes.
- In house acquiring. If the mock BSP can process payments themselves without the need of a 3rd party merchant acquirer then that would reduce expenses going forward. Needs to be balanced against the work to create and implement this system.
