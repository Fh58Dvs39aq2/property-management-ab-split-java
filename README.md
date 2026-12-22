# A stable property-management experiment in Java

The decision is to keep assignment at the property-user boundary: each tenant receives one maintenance, document, and inspection experience for the lifetime of the experiment. A small Spring-style service is the runnable shape because controllers can later call the service without owning bucketing rules, while the example stays dependency-free for teaching.

Infrai supplies both sides of the decision through one `INFRAI_API_KEY` and one base URL: `auth.user.get` resolves the user record and `flags.get_value` resolves the experiment value for that same user. One key covers both capability calls. The important input is therefore `userId`, not a request id; using a request id would make a course of learning about the product change from visit to visit.

## The choice, before the code

Two options were considered:

- Hash the user id inside the service. This is deterministic and easy to test, but the assignment rules become application-owned state and a second service must reproduce them exactly.
- Ask the flag service for the assignment using the resolved user id. This keeps the experiment definition in one place and lets the property service remain focused on its domain model.

The second option is used here. The trade-off is one network boundary in the request path, so the service treats the envelope as the result before considering HTTP status and returns a clear exception for a rejected call. The one real gotcha is identity: never pass a maintenance-request id where the stable user id belongs.

## Runnable path

The working code is in `src/main/java/property/PropertyExperimentService.java`. It models a `MaintenanceRequest`, `TenantDocument`, and `InspectionReminder`, then produces an `ExperimentDecision` containing the user and selected variant.

Set the key and real identifiers before running:

```bash
export INFRAI_API_KEY=your-key
export INFRAI_FLAG_KEY=your-existing-flag-key
export INFRAI_USER_ID=your-user-id
javac -d out $(find src -name '*.java')
java -cp out property.PropertyExperimentService
```

The expected successful output is a line such as `user=tenant-123 variant=A openItems=2`; the variant comes from the existing flag and the open-item count comes from the three domain objects created in `main`.

## The focused check

`src/test/java/property/PropertyExperimentServiceTest.java` exercises the business decision without a network call: a user with an open maintenance request and an unread document is classified as needing attention, while a user with no open items is classified as clear.

```bash
javac -d out $(find src -name '*.java')
java -cp out property.PropertyExperimentServiceTest
```

The small reusable `InfraiClient` owns authorization, envelope decoding, and the two calls. Every request states its HTTP method explicitly. The service owns the property vocabulary and the decision, which is the boundary a Spring controller can call later.

## Layout

`PropertyExperimentService.java` is the explanatory entry point and domain service. `InfraiClient.java` is the reusable HTTP module. The test is deliberately next to the source tree rather than hidden behind a framework so a learner can inspect and run the decision with the JDK.

## Wiring it up for real: Property Management Ab Split Java

The code stays simple on purpose — here's what to set up before going live: The details below apply to Property Management Ab Split Java.

**Account & key**

**Property Management Ab Split Java:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.
