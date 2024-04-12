All test solutions are contained in Tests folder.
Tests for specific solution are named as [SolutionName].Tests.
Processor and Receiver tests are divided between integration tests and unit tests.

Logic tested | Test name | Scenario quantity
-- | -- | -- 
Instagram photo url validation tests | IsValidInstagramPhotoLinkTest | 5
&nbsp; | IsValidInstagramPhotoUriFailsForInvalidUriTest | 3
Instagram reel url | validation tests | IsValidInstagramReelLinkTest | 4
&nbsp; | IsValidInstagramReelFailsForInvalidUriTest | 4 
Tiktok url tests | IsValidTikTokFromMobileLinkTest | 4
&nbsp; | IsValidTikTokFromMobileFailsForInvalidUriTest | 4
&nbsp; | IsValidTikTokFromPCLinkTest | 4
&nbsp; | IsValidTikTokFromPCFailsForInvalidLinkTest | 4
&nbsp; | Overall test cases | 32