# (DRAFT) Convergence Test Plan (DRAFT)

Test Categories

-	Identify functional tests that must still pass (positive and negative)
-	Validate sequence of events completes successfully 
o	Generative tests
o	Against mimic to simulate a perfect world
-	Corner cases – 
o	min/max, cool down (policy cool downs) – note that group cool downs are essentially meaningless post convergence
o	This is tested with Generative – non-conforming tests are examined and added to Trial as part of a regression suite
-	Integration (i.e. Error injection)
•	Part of this could be validation not yet implemented back-off behavior
o	Catalog known Identity errors
o	Catalog known Nova errors
o	Catalog known CLB errors
o	Revise/update RBAC/Repose tests in Cloudroast


Test Cases (Preliminary list)
-	Parts of this list will be created through generative testing, as such, attempting to manually write an exhaustive list is not an effective use of time
-	Preliminary Case List
o	Verify correct response to Nova 500 on create
•	TBD behavior – Back-off?
o	Verify correct response to Nova error but server still created
o	Verify correct response to error on delete server
o	Verify correct response to unable to remove node from LB
o	Verify TBD behavior when group with CLB and max > 25 is scaled up past CLB limit
•	TBD – Warning? Back-off?
o	Verify that if metadata is altered or removed, other groups on the tenant maintain function (Robustness Test)
•	This should be examined to ensure is not trying to test negative space and has quantifiable criteria
o	Verify impersonation failure generates event
•	To be implemented (and the behavior defined)
o	API Tests (CloudRoast – already exist)
•	X tests in Café, Y are analyzed for convergence
•	CRUD operations
o	Verify simple scaling operation
•	Create with 0 min, scale up
•	Create with 2 min – confirm, scale up
•	Create with 0  - scale up 5 – scale down 2
•	Create with single CLB, scale up by x
•	Create with multiple CLB, scale up by x
Convergence Testing Completion Criteria
-	All existing café tests have been evaluated for applicability post convergence
-	Café API tests are updated for convergence as needed (expected to be minimal)
-	Define, mark, and automate with Jenkins a minimal set of gating tests
o	Provide a justification for why selected tests are sufficient gating
•	Code coverage requirements? Check common error cases?
-	Implement all cases in the above test case list that apply to completed and defined autoscale behavior
-	



Failure Modes

-	Overshoot
-	Undershoot
-	Below desired and no action
o	Need a way to measure no progress is being made
•	Generative? (See Risks RE: Whitebox)
-	Above desired and no action
o	Need a way to measure no progress is being made
•	Generative? (See Risks RE: Whitebox)


Corner Cases
-	Policy race conditions
o	Scheduled policy timing issues
-	Group min & max
o	To be determined behavior for groups with a CLB and max over 25 (or 50 if manually overridden)
o	Non request validation covered by Generative
-	Policy/Group cooldown


Coverage

-	Unit test
o	Run coverage of unit tests, Coverage = TBD% (Goal 100%)
-	API tests (Café)
o	Coverage = TBD% (not expected to reach 100, will determine acceptable after seeing current, but at least 75%) 
-	Integration Tests (Trial)
o	Coverage = TBD%


Test Strategy and grouping?
-	Gating tests
o	Which tests are gating?
o	Run against mimic
•	Might not include all error injection tests for time considerations
o	Coverage of gating tests
o	Run every Push
o	Automated in Jenkins (TODO: provide links)
-	Regression Test suite
o	Identify all tests that compose the system test suite
o	Run against mimic
o	Includes all error injection tests
o	Run against live hardware
•	different data centers
•	different server images
•	TBD schedule
-	Generative Tests
o	Run at TBD schedule
•	Discrepancies identified are analyzed and added as Trial regression tests



Environment 
-	Tools
o	Python/Twisted Python
o	CloudCafe (version?)
•	List SHAs being used
o	Mock/Unit test
o	Trial
o	Jenkins
o	Coveralls?
-	Where tests are located
-	How to execute tests
-	Justification for tool choices
-	RCV3 requires a separate test account since a rackconnect enabled account cannot create non RCV3 servers
-	TODO: Provide link to internal secure list of test accounts being used


Risks and Unknowns
-	Certain aspects of Autoscale behavior are not defined
o	Examples
•	warning of over max for CLB
•	Rolling updates (or not) based on launch config changes	
•	My understanding is that currently no changes are rolled – at one point it was thought that CLB would be, but now we are storing CLB config in meta-data at creation and so check compliance against that data rather than the config
•	What if any warning if there are massive auth failures across accounts?
o	Deadlines
o	Inability to perform complete black box testing
•	Since the point of the system is to black box any errors, some level of internal knowledge and visibility is required in order to perform integration tests and verify correct handling of external failures

