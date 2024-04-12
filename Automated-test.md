All test solutions are contained in Tests folder.
Tests for specific solution are named as [SolutionName].Tests.
Processor and Receiver tests are divided between integration tests and unit tests.

Logic tested | Test name | Scenario quantity
-------------|-----------|
Instagram photo url validation tests | IsValidInstagramPhotoLinkTest | 5
| IsValidInstagramPhotoUriFailsForInvalidUriTest | 3
Instagram reel url | validation tests | IsValidInstagramReelLinkTest | 4
| IsValidInstagramReelFailsForInvalidUriTest | 4 
Tiktok url tests | IsValidTikTokFromMobileLinkTest | 4
| IsValidTikTokFromMobileFailsForInvalidUriTest | 4
| IsValidTikTokFromPCLinkTest | 4
| IsValidTikTokFromPCFailsForInvalidLinkTest | 4
| Overall test cases | 32