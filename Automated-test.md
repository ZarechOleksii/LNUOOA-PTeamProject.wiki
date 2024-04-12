All test solutions are contained in Tests folder.
Tests for specific solution are named as [SolutionName].Tests.
Processor and Receiver tests are divided between integration tests and unit tests.

# Processor
## Unit tests
Logic tested | Test name | Scenario quantity
-- | -- | -- 
**Instagram photo url validation tests** | `IsValidInstagramPhotoLinkTest` | 5
&nbsp; | `IsValidInstagramPhotoUriFailsForInvalidUriTest` | 3
**Instagram reel url validation tests** | `IsValidInstagramReelLinkTest` | 4
&nbsp; | `IsValidInstagramReelFailsForInvalidUriTest` | 4 
**Tiktok url tests** | `IsValidTikTokFromMobileLinkTest` | 4
&nbsp; | `IsValidTikTokFromMobileFailsForInvalidUriTest` | 4
&nbsp; | `IsValidTikTokFromPCLinkTest` | 4
&nbsp; | `IsValidTikTokFromPCFailsForInvalidLinkTest` | 4
&nbsp; | Overall test cases | 32
## Integration tests
Logic tested | Test name | Scenario quantity
-- | -- | -- 
**Send media command response tests** | `SendMedia_ReturnsOk` | 2
&nbsp; | `SendMedia_InvalidRequestUrl_ReturnsBadRequest` | 6
&nbsp; | Overall test cases | 8

# Receiver
## Unit tests
Logic tested | Test name | Scenario quantity
-- | -- | -- 
**Update handler tests** | `IsValidLinkTest` | 5
&nbsp; | `IsValidLinkTestFailsForInvalidLink` | 3
&nbsp; | Overall test cases | 8
## Integration tests
Logic tested | Test name | Scenario quantity
-- | -- | -- 
**Bot command response tests** | `SendMedia_NoHeaderFromWebhook_ReturnsUnauthorized` | 1
&nbsp; | `SendMedia_AllIsWell_ReturnsSuccess` | 1
&nbsp; | Overall test cases | 2

# Shared
## Unit tests
Logic tested | Test name | Scenario quantity
-- | -- | -- 
**Configuration getter logic tests** | `GetConfiguration_ReturnsCorrect` | 1
&nbsp; | `GetConfiguration_ReturnsNull` | 1
&nbsp; | Overall test cases | 2