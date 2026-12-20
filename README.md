# FlowHunt

FlowHunt API


## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/flowhunt-php-sdk.git"
    }
  ],
  "require": {
    "GIT_USER_ID/flowhunt-php-sdk": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/FlowHunt/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure API key authorization: APIKeyHeader
$config = FlowHunt\Configuration::getDefaultConfiguration()->setApiKey('Api-Key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = FlowHunt\Configuration::getDefaultConfiguration()->setApiKeyPrefix('Api-Key', 'Bearer');

// Configure Bearer authorization: HTTPBearer
$config = FlowHunt\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new FlowHunt\Api\AIProjectsLibraryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$template_id = 'template_id_example'; // string
$workspace_id = 'workspace_id_example'; // string

try {
    $result = $apiInstance->getAiProjectsTemplate($template_id, $workspace_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIProjectsLibraryApi->getAiProjectsTemplate: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AIProjectsLibraryApi* | [**getAiProjectsTemplate**](docs/Api/AIProjectsLibraryApi.md#getaiprojectstemplate) | **GET** /v2/ai_projects_library/templates/{template_id} | Get Ai Projects Template
*AIProjectsLibraryApi* | [**listAiProjectsTemplates**](docs/Api/AIProjectsLibraryApi.md#listaiprojectstemplates) | **GET** /v2/ai_projects_library/templates | List Ai Projects Templates
*AIStudioLibraryApi* | [**getAiStudioTemplate**](docs/Api/AIStudioLibraryApi.md#getaistudiotemplate) | **GET** /v2/ai_studio_library/templates/{template_id} | Get Ai Studio Template
*AIStudioLibraryApi* | [**listAiStudioTemplates**](docs/Api/AIStudioLibraryApi.md#listaistudiotemplates) | **GET** /v2/ai_studio_library/templates | List Ai Studio Templates
*AIStudioMCPApi* | [**getAistudioMcpConnection**](docs/Api/AIStudioMCPApi.md#getaistudiomcpconnection) | **GET** /v2/aistudio/mcp | Get Aistudio Mcp Connection
*AIStudioMCPApi* | [**listAistudioMcpConnections**](docs/Api/AIStudioMCPApi.md#listaistudiomcpconnections) | **GET** /v2/aistudio/mcp/connections | List Aistudio Mcp Connections
*AIStudioMCPApi* | [**revokeAistudioMcpConnection**](docs/Api/AIStudioMCPApi.md#revokeaistudiomcpconnection) | **DELETE** /v2/aistudio/mcp/connections/{connection_id} | Revoke Aistudio Mcp Connection
*AIStudioOnboardingApi* | [**generateAistudioSystemPrompt**](docs/Api/AIStudioOnboardingApi.md#generateaistudiosystemprompt) | **POST** /v2/aistudio/onboarding/generate-system-prompt | Generate Aistudio System Prompt
*AgentGridsApi* | [**bulkDeleteAgentGridRows**](docs/Api/AgentGridsApi.md#bulkdeleteagentgridrows) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk-delete | Bulk-delete rows
*AgentGridsApi* | [**createAgentGrid**](docs/Api/AgentGridsApi.md#createagentgrid) | **POST** /v2/agent_grids/ | Create a Flow Table
*AgentGridsApi* | [**deleteAgentGrid**](docs/Api/AgentGridsApi.md#deleteagentgrid) | **DELETE** /v2/agent_grids/{agent_grid_id} | Delete a Flow Table
*AgentGridsApi* | [**deleteAgentGridRow**](docs/Api/AgentGridsApi.md#deleteagentgridrow) | **DELETE** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Delete a row
*AgentGridsApi* | [**getAgentGrid**](docs/Api/AgentGridsApi.md#getagentgrid) | **GET** /v2/agent_grids/{agent_grid_id} | Get a Flow Table
*AgentGridsApi* | [**getAgentGridCsvExportStatus**](docs/Api/AgentGridsApi.md#getagentgridcsvexportstatus) | **GET** /v2/agent_grids/{agent_grid_id}/export-csv/{task_id} | Poll async CSV export status
*AgentGridsApi* | [**getImportStatus**](docs/Api/AgentGridsApi.md#getimportstatus) | **GET** /v2/agent_grids/{agent_grid_id}/import-status/{import_id} | Get import status
*AgentGridsApi* | [**importAgentGridCsv**](docs/Api/AgentGridsApi.md#importagentgridcsv) | **POST** /v2/agent_grids/{agent_grid_id}/import-csv | Import CSV
*AgentGridsApi* | [**insertRow**](docs/Api/AgentGridsApi.md#insertrow) | **POST** /v2/agent_grids/{agent_grid_id}/rows | Insert a row
*AgentGridsApi* | [**insertRowsBulk**](docs/Api/AgentGridsApi.md#insertrowsbulk) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk | Bulk insert rows
*AgentGridsApi* | [**listAgentGrids**](docs/Api/AgentGridsApi.md#listagentgrids) | **GET** /v2/agent_grids/ | List all Flow Tables
*AgentGridsApi* | [**searchAgentGrids**](docs/Api/AgentGridsApi.md#searchagentgrids) | **POST** /v2/agent_grids/search | Search Flow Tables
*AgentGridsApi* | [**searchRows**](docs/Api/AgentGridsApi.md#searchrows) | **POST** /v2/agent_grids/{agent_grid_id}/search | Search rows
*AgentGridsApi* | [**startAgentGridCsvExport**](docs/Api/AgentGridsApi.md#startagentgridcsvexport) | **POST** /v2/agent_grids/{agent_grid_id}/export-csv | Start async CSV export
*AgentGridsApi* | [**updateAgentGrid**](docs/Api/AgentGridsApi.md#updateagentgrid) | **PUT** /v2/agent_grids/{agent_grid_id} | Update a Flow Table
*AgentGridsApi* | [**updateAgentGridRow**](docs/Api/AgentGridsApi.md#updateagentgridrow) | **PUT** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Update a row
*AgentTeamProjectsApi* | [**cancelChat**](docs/Api/AgentTeamProjectsApi.md#cancelchat) | **POST** /v2/projects/{project_id}/chat/{session_id}/cancel | Cancel Chat
*AgentTeamProjectsApi* | [**createProject**](docs/Api/AgentTeamProjectsApi.md#createproject) | **POST** /v2/projects/create | Create Project
*AgentTeamProjectsApi* | [**deleteAgentTeamProject**](docs/Api/AgentTeamProjectsApi.md#deleteagentteamproject) | **DELETE** /v2/projects/{project_id} | Delete Agent Team Project
*AgentTeamProjectsApi* | [**generateSuggestions**](docs/Api/AgentTeamProjectsApi.md#generatesuggestions) | **POST** /v2/projects/{project_id}/suggestions/generate | Generate Suggestions
*AgentTeamProjectsApi* | [**generateTitle**](docs/Api/AgentTeamProjectsApi.md#generatetitle) | **POST** /v2/projects/{project_id}/chat/{session_id}/generate-title | Generate Title
*AgentTeamProjectsApi* | [**getProject**](docs/Api/AgentTeamProjectsApi.md#getproject) | **GET** /v2/projects/{project_id} | Get Project
*AgentTeamProjectsApi* | [**getSuggestions**](docs/Api/AgentTeamProjectsApi.md#getsuggestions) | **GET** /v2/projects/{project_id}/suggestions | Get Suggestions
*AgentTeamProjectsApi* | [**hitlRespond**](docs/Api/AgentTeamProjectsApi.md#hitlrespond) | **POST** /v2/projects/{project_id}/chat/{session_id}/hitl-respond | Hitl Respond
*AgentTeamProjectsApi* | [**pollChat**](docs/Api/AgentTeamProjectsApi.md#pollchat) | **POST** /v2/projects/{project_id}/chat/{session_id}/events/{from_timestamp} | Poll Chat
*AgentTeamProjectsApi* | [**pollGenerateAgentConfig**](docs/Api/AgentTeamProjectsApi.md#pollgenerateagentconfig) | **POST** /v2/projects/generate-agent-config/{session_id}/events/{from_timestamp} | Poll Generate Agent Config
*AgentTeamProjectsApi* | [**searchProjects**](docs/Api/AgentTeamProjectsApi.md#searchprojects) | **POST** /v2/projects/ | Search Projects
*AgentTeamProjectsApi* | [**startChat**](docs/Api/AgentTeamProjectsApi.md#startchat) | **POST** /v2/projects/{project_id}/chat | Start Chat
*AgentTeamProjectsApi* | [**startGenerateAgentConfig**](docs/Api/AgentTeamProjectsApi.md#startgenerateagentconfig) | **POST** /v2/projects/generate-agent-config | Start Generate Agent Config
*AgentTeamProjectsApi* | [**testChannelConnection**](docs/Api/AgentTeamProjectsApi.md#testchannelconnection) | **POST** /v2/projects/channels/test | Test Channel Connection
*AgentTeamProjectsApi* | [**updateProject**](docs/Api/AgentTeamProjectsApi.md#updateproject) | **PUT** /v2/projects/{project_id} | Update Project
*AirtableApi* | [**getAirtableBases**](docs/Api/AirtableApi.md#getairtablebases) | **GET** /v2/integrations/airtable/ | Get Airtable Bases
*AirtableApi* | [**getAirtableTables**](docs/Api/AirtableApi.md#getairtabletables) | **GET** /v2/integrations/airtable/bases/{base_id}/tables | Get Airtable Tables
*AmICitedAccessibilityReviewApi* | [**checkA11yReviewPage**](docs/Api/AmICitedAccessibilityReviewApi.md#checka11yreviewpage) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/check | Check A11Y Review Page
*AmICitedAccessibilityReviewApi* | [**getA11yReviewPage**](docs/Api/AmICitedAccessibilityReviewApi.md#geta11yreviewpage) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/page | Get A11Y Review Page
*AmICitedAccessibilityReviewApi* | [**listA11yReviews**](docs/Api/AmICitedAccessibilityReviewApi.md#lista11yreviews) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/pages | List A11Y Reviews
*AmICitedAccessibilityReviewApi* | [**scheduleA11yReview**](docs/Api/AmICitedAccessibilityReviewApi.md#schedulea11yreview) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/schedule | Schedule A11Y Review
*AmICitedAdminFingerprintsApi* | [**createFingerprint**](docs/Api/AmICitedAdminFingerprintsApi.md#createfingerprint) | **POST** /v2/amicited/admin/fingerprints | Create Fingerprint
*AmICitedAdminFingerprintsApi* | [**deleteFingerprint**](docs/Api/AmICitedAdminFingerprintsApi.md#deletefingerprint) | **DELETE** /v2/amicited/admin/fingerprints/{fingerprint_id} | Delete Fingerprint
*AmICitedAdminFingerprintsApi* | [**getHealthSummary**](docs/Api/AmICitedAdminFingerprintsApi.md#gethealthsummary) | **GET** /v2/amicited/admin/fingerprints/health | Get Health Summary
*AmICitedAdminFingerprintsApi* | [**listFingerprints**](docs/Api/AmICitedAdminFingerprintsApi.md#listfingerprints) | **GET** /v2/amicited/admin/fingerprints | List Fingerprints
*AmICitedAdminFingerprintsApi* | [**reactivateFingerprint**](docs/Api/AmICitedAdminFingerprintsApi.md#reactivatefingerprint) | **POST** /v2/amicited/admin/fingerprints/{fingerprint_id}/reactivate | Reactivate Fingerprint
*AmICitedAdsRadarApi* | [**getAdsRadar**](docs/Api/AmICitedAdsRadarApi.md#getadsradar) | **GET** /v2/amicited/analytics/ad-radar | Get Ads Radar
*AmICitedAnalyticsApi* | [**compareUrlCitationAnalysis**](docs/Api/AmICitedAnalyticsApi.md#compareurlcitationanalysis) | **POST** /v2/amicited/analytics/prompt-citation-analysis/compare | Compare Url Citation Analysis
*AmICitedAnalyticsApi* | [**getCitationsTimeseries**](docs/Api/AmICitedAnalyticsApi.md#getcitationstimeseries) | **GET** /v2/amicited/analytics/citations-timeseries | Get Citations Timeseries
*AmICitedAnalyticsApi* | [**getDashboardMetrics**](docs/Api/AmICitedAnalyticsApi.md#getdashboardmetrics) | **GET** /v2/amicited/analytics/dashboard-metrics | Get Dashboard Metrics
*AmICitedAnalyticsApi* | [**getDomainSemanticMap**](docs/Api/AmICitedAnalyticsApi.md#getdomainsemanticmap) | **GET** /v2/amicited/analytics/domain-semantic-map | Get Domain Semantic Map
*AmICitedAnalyticsApi* | [**getDomainSemanticMapStatus**](docs/Api/AmICitedAnalyticsApi.md#getdomainsemanticmapstatus) | **GET** /v2/amicited/analytics/domain-semantic-map/status | Get Domain Semantic Map Status
*AmICitedAnalyticsApi* | [**getObservedAds**](docs/Api/AmICitedAnalyticsApi.md#getobservedads) | **GET** /v2/amicited/analytics/observed-ads | Get Observed Ads
*AmICitedAnalyticsApi* | [**getPromptCitationAnalysis**](docs/Api/AmICitedAnalyticsApi.md#getpromptcitationanalysis) | **GET** /v2/amicited/analytics/prompt-citation-analysis | Get Prompt Citation Analysis
*AmICitedAnalyticsApi* | [**getPromptCitationReport**](docs/Api/AmICitedAnalyticsApi.md#getpromptcitationreport) | **GET** /v2/amicited/analytics/prompt-citation-analysis/report | Get Prompt Citation Report
*AmICitedAnalyticsApi* | [**getPromptCitedPageChanges**](docs/Api/AmICitedAnalyticsApi.md#getpromptcitedpagechanges) | **GET** /v2/amicited/analytics/prompt-cited-page-changes | Get Prompt Cited Page Changes
*AmICitedAnalyticsApi* | [**getPromptDetail**](docs/Api/AmICitedAnalyticsApi.md#getpromptdetail) | **GET** /v2/amicited/analytics/prompt-detail | Get Prompt Detail
*AmICitedAnalyticsApi* | [**getPromptResponseHistory**](docs/Api/AmICitedAnalyticsApi.md#getpromptresponsehistory) | **GET** /v2/amicited/analytics/prompt-response-history | Get Prompt Response History
*AmICitedAnalyticsApi* | [**getPromptSemanticMap**](docs/Api/AmICitedAnalyticsApi.md#getpromptsemanticmap) | **GET** /v2/amicited/analytics/prompt-semantic-map | Get Prompt Semantic Map
*AmICitedAnalyticsApi* | [**getPromptSemanticMapStatus**](docs/Api/AmICitedAnalyticsApi.md#getpromptsemanticmapstatus) | **GET** /v2/amicited/analytics/prompt-semantic-map/status | Get Prompt Semantic Map Status
*AmICitedAnalyticsApi* | [**getPromptsMetrics**](docs/Api/AmICitedAnalyticsApi.md#getpromptsmetrics) | **GET** /v2/amicited/analytics/prompts-metrics | Get Prompts Metrics
*AmICitedAnalyticsApi* | [**getSetupStatus**](docs/Api/AmICitedAnalyticsApi.md#getsetupstatus) | **GET** /v2/amicited/analytics/setup-status | Get Setup Status
*AmICitedAnalyticsApi* | [**getShoppingMetrics**](docs/Api/AmICitedAnalyticsApi.md#getshoppingmetrics) | **GET** /v2/amicited/analytics/shopping | Get Shopping Metrics
*AmICitedAnalyticsApi* | [**getSourceDetail**](docs/Api/AmICitedAnalyticsApi.md#getsourcedetail) | **GET** /v2/amicited/analytics/source-detail | Get Source Detail
*AmICitedAnalyticsApi* | [**getSourceGroups**](docs/Api/AmICitedAnalyticsApi.md#getsourcegroups) | **GET** /v2/amicited/analytics/sources-metrics/groups | Get Source Groups
*AmICitedAnalyticsApi* | [**getSourceUrls**](docs/Api/AmICitedAnalyticsApi.md#getsourceurls) | **GET** /v2/amicited/analytics/sources-metrics/urls | Get Source Urls
*AmICitedAnalyticsApi* | [**getSourcesMetrics**](docs/Api/AmICitedAnalyticsApi.md#getsourcesmetrics) | **GET** /v2/amicited/analytics/sources-metrics | Get Sources Metrics
*AmICitedAnalyticsApi* | [**listPromptCitationReports**](docs/Api/AmICitedAnalyticsApi.md#listpromptcitationreports) | **GET** /v2/amicited/analytics/prompt-citation-analysis/reports | List Prompt Citation Reports
*AmICitedAnalyticsApi* | [**regenerateDomainSemanticMap**](docs/Api/AmICitedAnalyticsApi.md#regeneratedomainsemanticmap) | **POST** /v2/amicited/analytics/domain-semantic-map/regenerate | Regenerate Domain Semantic Map
*AmICitedAnalyticsApi* | [**regeneratePromptSemanticMap**](docs/Api/AmICitedAnalyticsApi.md#regeneratepromptsemanticmap) | **POST** /v2/amicited/analytics/prompt-semantic-map/regenerate | Regenerate Prompt Semantic Map
*AmICitedAnnotationReportsApi* | [**getAnnotationReportLedger**](docs/Api/AmICitedAnnotationReportsApi.md#getannotationreportledger) | **GET** /v2/amicited/annotation-reports/ledger | Get Annotation Report Ledger
*AmICitedAnnotationReportsApi* | [**getAnnotationReportRollups**](docs/Api/AmICitedAnnotationReportsApi.md#getannotationreportrollups) | **GET** /v2/amicited/annotation-reports/rollups | Get Annotation Report Rollups
*AmICitedAnnotationReportsApi* | [**getAnnotationReportSummary**](docs/Api/AmICitedAnnotationReportsApi.md#getannotationreportsummary) | **GET** /v2/amicited/annotation-reports/summary | Get Annotation Report Summary
*AmICitedAnnotationsApi* | [**bulkMutateAnnotations**](docs/Api/AmICitedAnnotationsApi.md#bulkmutateannotations) | **POST** /v2/amicited/annotations/bulk | Bulk Mutate Annotations
*AmICitedAnnotationsApi* | [**closeAnnotation**](docs/Api/AmICitedAnnotationsApi.md#closeannotation) | **POST** /v2/amicited/annotations/{annotation_id}/close | Close Annotation
*AmICitedAnnotationsApi* | [**createAnnotation**](docs/Api/AmICitedAnnotationsApi.md#createannotation) | **POST** /v2/amicited/annotations | Create Annotation
*AmICitedAnnotationsApi* | [**deleteAnnotation**](docs/Api/AmICitedAnnotationsApi.md#deleteannotation) | **DELETE** /v2/amicited/annotations/{annotation_id} | Delete Annotation
*AmICitedAnnotationsApi* | [**getAnnotation**](docs/Api/AmICitedAnnotationsApi.md#getannotation) | **GET** /v2/amicited/annotations/{annotation_id} | Get Annotation
*AmICitedAnnotationsApi* | [**getAnnotationBehaviour**](docs/Api/AmICitedAnnotationsApi.md#getannotationbehaviour) | **GET** /v2/amicited/annotations/{annotation_id}/behaviour | Get Annotation Behaviour
*AmICitedAnnotationsApi* | [**getAnnotationMetricRegistry**](docs/Api/AmICitedAnnotationsApi.md#getannotationmetricregistry) | **GET** /v2/amicited/annotations/metric-registry | Get Annotation Metric Registry
*AmICitedAnnotationsApi* | [**getAnnotationOverlay**](docs/Api/AmICitedAnnotationsApi.md#getannotationoverlay) | **GET** /v2/amicited/annotations/overlay | Get Annotation Overlay
*AmICitedAnnotationsApi* | [**getAnnotationProgress**](docs/Api/AmICitedAnnotationsApi.md#getannotationprogress) | **GET** /v2/amicited/annotations/{annotation_id}/progress | Get Annotation Progress
*AmICitedAnnotationsApi* | [**getAnnotationSparklines**](docs/Api/AmICitedAnnotationsApi.md#getannotationsparklines) | **GET** /v2/amicited/annotations/sparklines | Get Annotation Sparklines
*AmICitedAnnotationsApi* | [**listAnnotations**](docs/Api/AmICitedAnnotationsApi.md#listannotations) | **GET** /v2/amicited/annotations | List Annotations
*AmICitedAnnotationsApi* | [**reopenAnnotation**](docs/Api/AmICitedAnnotationsApi.md#reopenannotation) | **POST** /v2/amicited/annotations/{annotation_id}/reopen | Reopen Annotation
*AmICitedAnnotationsApi* | [**resolveAnnotationCheckpoint**](docs/Api/AmICitedAnnotationsApi.md#resolveannotationcheckpoint) | **POST** /v2/amicited/annotations/{annotation_id}/checkpoints/{checkpoint_id}/resolve | Resolve Annotation Checkpoint
*AmICitedAnnotationsApi* | [**updateAnnotation**](docs/Api/AmICitedAnnotationsApi.md#updateannotation) | **PATCH** /v2/amicited/annotations/{annotation_id} | Update Annotation
*AmICitedArticlesApi* | [**deleteAmicitedArticle**](docs/Api/AmICitedArticlesApi.md#deleteamicitedarticle) | **DELETE** /v2/amicited/articles/{article_id} | Delete Amicited Article
*AmICitedArticlesApi* | [**exportAmicitedArticle**](docs/Api/AmICitedArticlesApi.md#exportamicitedarticle) | **GET** /v2/amicited/articles/{article_id}/export | Export Amicited Article
*AmICitedArticlesApi* | [**generateAmicitedArticle**](docs/Api/AmICitedArticlesApi.md#generateamicitedarticle) | **POST** /v2/amicited/articles/generate | Generate Amicited Article
*AmICitedArticlesApi* | [**getAmicitedArticle**](docs/Api/AmICitedArticlesApi.md#getamicitedarticle) | **GET** /v2/amicited/articles/{article_id} | Get Amicited Article
*AmICitedArticlesApi* | [**listAmicitedArticlePrompts**](docs/Api/AmICitedArticlesApi.md#listamicitedarticleprompts) | **GET** /v2/amicited/articles/{article_id}/prompts | List Amicited Article Prompts
*AmICitedArticlesApi* | [**listAmicitedArticles**](docs/Api/AmICitedArticlesApi.md#listamicitedarticles) | **GET** /v2/amicited/articles | List Amicited Articles
*AmICitedArticlesApi* | [**retryAmicitedArticle**](docs/Api/AmICitedArticlesApi.md#retryamicitedarticle) | **POST** /v2/amicited/articles/{article_id}/retry | Retry Amicited Article
*AmICitedArticlesApi* | [**setAmicitedArticlePublicShare**](docs/Api/AmICitedArticlesApi.md#setamicitedarticlepublicshare) | **PATCH** /v2/amicited/articles/{article_id}/public-share | Set Amicited Article Public Share
*AmICitedArticlesApi* | [**updateAmicitedArticle**](docs/Api/AmICitedArticlesApi.md#updateamicitedarticle) | **PATCH** /v2/amicited/articles/{article_id} | Update Amicited Article
*AmICitedBacklinksApi* | [**bulkBacklinkAction**](docs/Api/AmICitedBacklinksApi.md#bulkbacklinkaction) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk-action | Bulk Backlink Action
*AmICitedBacklinksApi* | [**createBacklink**](docs/Api/AmICitedBacklinksApi.md#createbacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks | Create Backlink
*AmICitedBacklinksApi* | [**createBacklinksBulk**](docs/Api/AmICitedBacklinksApi.md#createbacklinksbulk) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk | Create Backlinks Bulk
*AmICitedBacklinksApi* | [**deleteBacklink**](docs/Api/AmICitedBacklinksApi.md#deletebacklink) | **DELETE** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Delete Backlink
*AmICitedBacklinksApi* | [**getBacklink**](docs/Api/AmICitedBacklinksApi.md#getbacklink) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Get Backlink
*AmICitedBacklinksApi* | [**getBacklinkOrganicTimeseries**](docs/Api/AmICitedBacklinksApi.md#getbacklinkorganictimeseries) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-timeseries | Get Backlink Organic Timeseries
*AmICitedBacklinksApi* | [**getBacklinkOrganicTotals**](docs/Api/AmICitedBacklinksApi.md#getbacklinkorganictotals) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-totals | Get Backlink Organic Totals
*AmICitedBacklinksApi* | [**getBacklinkSourceMetrics**](docs/Api/AmICitedBacklinksApi.md#getbacklinksourcemetrics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics | Get Backlink Source Metrics
*AmICitedBacklinksApi* | [**getBacklinkStatistics**](docs/Api/AmICitedBacklinksApi.md#getbacklinkstatistics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/statistics | Get Backlink Statistics
*AmICitedBacklinksApi* | [**getBacklinkStatusHistory**](docs/Api/AmICitedBacklinksApi.md#getbacklinkstatushistory) | **GET** /v2/amicited/domains/{domain_id}/backlinks/status-history | Get Backlink Status History
*AmICitedBacklinksApi* | [**getBacklinkTraffic**](docs/Api/AmICitedBacklinksApi.md#getbacklinktraffic) | **GET** /v2/amicited/domains/{domain_id}/backlinks/traffic | Get Backlink Traffic
*AmICitedBacklinksApi* | [**getChecks**](docs/Api/AmICitedBacklinksApi.md#getchecks) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/checks | Get Checks
*AmICitedBacklinksApi* | [**getDailyStatus**](docs/Api/AmICitedBacklinksApi.md#getdailystatus) | **GET** /v2/amicited/domains/{domain_id}/backlinks/daily | Get Daily Status
*AmICitedBacklinksApi* | [**listBacklinkIds**](docs/Api/AmICitedBacklinksApi.md#listbacklinkids) | **GET** /v2/amicited/domains/{domain_id}/backlinks/ids | List Backlink Ids
*AmICitedBacklinksApi* | [**listBacklinks**](docs/Api/AmICitedBacklinksApi.md#listbacklinks) | **GET** /v2/amicited/domains/{domain_id}/backlinks | List Backlinks
*AmICitedBacklinksApi* | [**pauseBacklink**](docs/Api/AmICitedBacklinksApi.md#pausebacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/pause | Pause Backlink
*AmICitedBacklinksApi* | [**refreshBacklinkSourceMetrics**](docs/Api/AmICitedBacklinksApi.md#refreshbacklinksourcemetrics) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics/refresh | Refresh Backlink Source Metrics
*AmICitedBacklinksApi* | [**requestCheck**](docs/Api/AmICitedBacklinksApi.md#requestcheck) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/check | Request Check
*AmICitedBacklinksApi* | [**resumeBacklink**](docs/Api/AmICitedBacklinksApi.md#resumebacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/resume | Resume Backlink
*AmICitedBacklinksApi* | [**updateBacklink**](docs/Api/AmICitedBacklinksApi.md#updatebacklink) | **PATCH** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Update Backlink
*AmICitedBingPPCApi* | [**getBingPpcCampaigns**](docs/Api/AmICitedBingPPCApi.md#getbingppccampaigns) | **GET** /v2/amicited/bing-ppc-platform/campaigns | Get Bing Ppc Campaigns
*AmICitedBingPPCApi* | [**getBingPpcCountries**](docs/Api/AmICitedBingPPCApi.md#getbingppccountries) | **GET** /v2/amicited/bing-ppc-platform/countries | Get Bing Ppc Countries
*AmICitedBingPPCApi* | [**getBingPpcDevices**](docs/Api/AmICitedBingPPCApi.md#getbingppcdevices) | **GET** /v2/amicited/bing-ppc-platform/devices | Get Bing Ppc Devices
*AmICitedBingPPCApi* | [**getBingPpcKeywordGraph**](docs/Api/AmICitedBingPPCApi.md#getbingppckeywordgraph) | **GET** /v2/amicited/bing-ppc-platform/keyword-graph | Get Bing Ppc Keyword Graph
*AmICitedBingPPCApi* | [**getBingPpcKeywords**](docs/Api/AmICitedBingPPCApi.md#getbingppckeywords) | **GET** /v2/amicited/bing-ppc-platform/keywords | Get Bing Ppc Keywords
*AmICitedBingPPCApi* | [**getBingPpcOverview**](docs/Api/AmICitedBingPPCApi.md#getbingppcoverview) | **GET** /v2/amicited/bing-ppc-platform/overview | Get Bing Ppc Overview
*AmICitedBingPPCApi* | [**getBingPpcSearchTerms**](docs/Api/AmICitedBingPPCApi.md#getbingppcsearchterms) | **GET** /v2/amicited/bing-ppc-platform/search-terms | Get Bing Ppc Search Terms
*AmICitedBingWebmasterToolsApi* | [**generateIndexnowKey**](docs/Api/AmICitedBingWebmasterToolsApi.md#generateindexnowkey) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/generate-key | Generate Indexnow Key
*AmICitedBingWebmasterToolsApi* | [**getBingWmtCrawlIssues**](docs/Api/AmICitedBingWebmasterToolsApi.md#getbingwmtcrawlissues) | **GET** /v2/amicited/bing-webmaster-platform/crawl/issues | Get Bing Wmt Crawl Issues
*AmICitedBingWebmasterToolsApi* | [**getBingWmtCrawlStats**](docs/Api/AmICitedBingWebmasterToolsApi.md#getbingwmtcrawlstats) | **GET** /v2/amicited/bing-webmaster-platform/crawl/stats | Get Bing Wmt Crawl Stats
*AmICitedBingWebmasterToolsApi* | [**getBingWmtDirectories**](docs/Api/AmICitedBingWebmasterToolsApi.md#getbingwmtdirectories) | **GET** /v2/amicited/bing-webmaster-platform/directories | Get Bing Wmt Directories
*AmICitedBingWebmasterToolsApi* | [**getBingWmtOverview**](docs/Api/AmICitedBingWebmasterToolsApi.md#getbingwmtoverview) | **GET** /v2/amicited/bing-webmaster-platform/overview | Get Bing Wmt Overview
*AmICitedBingWebmasterToolsApi* | [**getBingWmtPages**](docs/Api/AmICitedBingWebmasterToolsApi.md#getbingwmtpages) | **GET** /v2/amicited/bing-webmaster-platform/pages | Get Bing Wmt Pages
*AmICitedBingWebmasterToolsApi* | [**getBingWmtQueries**](docs/Api/AmICitedBingWebmasterToolsApi.md#getbingwmtqueries) | **GET** /v2/amicited/bing-webmaster-platform/queries | Get Bing Wmt Queries
*AmICitedBingWebmasterToolsApi* | [**getBingWmtUrlSubmissionQuota**](docs/Api/AmICitedBingWebmasterToolsApi.md#getbingwmturlsubmissionquota) | **GET** /v2/amicited/bing-webmaster-platform/url-submission/quota | Get Bing Wmt Url Submission Quota
*AmICitedBingWebmasterToolsApi* | [**getIndexnowStatus**](docs/Api/AmICitedBingWebmasterToolsApi.md#getindexnowstatus) | **GET** /v2/amicited/bing-webmaster-platform/indexnow/ | Get Indexnow Status
*AmICitedBingWebmasterToolsApi* | [**setIndexnowAutoSubmit**](docs/Api/AmICitedBingWebmasterToolsApi.md#setindexnowautosubmit) | **PATCH** /v2/amicited/bing-webmaster-platform/indexnow/auto-submit | Set Indexnow Auto Submit
*AmICitedBingWebmasterToolsApi* | [**setIndexnowKey**](docs/Api/AmICitedBingWebmasterToolsApi.md#setindexnowkey) | **PUT** /v2/amicited/bing-webmaster-platform/indexnow/key | Set Indexnow Key
*AmICitedBingWebmasterToolsApi* | [**submitBingWmtUrl**](docs/Api/AmICitedBingWebmasterToolsApi.md#submitbingwmturl) | **POST** /v2/amicited/bing-webmaster-platform/url-submission | Submit Bing Wmt Url
*AmICitedBingWebmasterToolsApi* | [**submitBingWmtUrlBatch**](docs/Api/AmICitedBingWebmasterToolsApi.md#submitbingwmturlbatch) | **POST** /v2/amicited/bing-webmaster-platform/url-submission/batch | Submit Bing Wmt Url Batch
*AmICitedBingWebmasterToolsApi* | [**submitIndexnowUrls**](docs/Api/AmICitedBingWebmasterToolsApi.md#submitindexnowurls) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/submit | Submit Indexnow Urls
*AmICitedBingWebmasterToolsApi* | [**verifyIndexnowKeyFile**](docs/Api/AmICitedBingWebmasterToolsApi.md#verifyindexnowkeyfile) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/verify-key-file | Verify Indexnow Key File
*AmICitedBrandBookApi* | [**createBrandBookSection**](docs/Api/AmICitedBrandBookApi.md#createbrandbooksection) | **POST** /v2/amicited/brand-book/sections | Create Brand Book Section
*AmICitedBrandBookApi* | [**deleteBrandBookSection**](docs/Api/AmICitedBrandBookApi.md#deletebrandbooksection) | **DELETE** /v2/amicited/brand-book/sections/{section_id} | Delete Brand Book Section
*AmICitedBrandBookApi* | [**getBrandBook**](docs/Api/AmICitedBrandBookApi.md#getbrandbook) | **GET** /v2/amicited/brand-book | Get Brand Book
*AmICitedBrandBookApi* | [**getBrandBookSection**](docs/Api/AmICitedBrandBookApi.md#getbrandbooksection) | **GET** /v2/amicited/brand-book/sections/{section_id} | Get Brand Book Section
*AmICitedBrandBookApi* | [**getBrandBookSectionVersion**](docs/Api/AmICitedBrandBookApi.md#getbrandbooksectionversion) | **GET** /v2/amicited/brand-book/sections/{section_id}/versions/{version_id} | Get Brand Book Section Version
*AmICitedBrandBookApi* | [**getBrandBookSkill**](docs/Api/AmICitedBrandBookApi.md#getbrandbookskill) | **GET** /v2/amicited/brand-book/skill | Get Brand Book Skill
*AmICitedBrandBookApi* | [**listBrandBookSectionVersions**](docs/Api/AmICitedBrandBookApi.md#listbrandbooksectionversions) | **GET** /v2/amicited/brand-book/sections/{section_id}/versions | List Brand Book Section Versions
*AmICitedBrandBookApi* | [**restoreBrandBookSectionVersion**](docs/Api/AmICitedBrandBookApi.md#restorebrandbooksectionversion) | **POST** /v2/amicited/brand-book/sections/{section_id}/versions/{version_id}/restore | Restore Brand Book Section Version
*AmICitedBrandBookApi* | [**saveBrandBookSource**](docs/Api/AmICitedBrandBookApi.md#savebrandbooksource) | **POST** /v2/amicited/brand-book/source | Save Brand Book Source
*AmICitedBrandBookApi* | [**updateBrandBookSection**](docs/Api/AmICitedBrandBookApi.md#updatebrandbooksection) | **PATCH** /v2/amicited/brand-book/sections/{section_id} | Update Brand Book Section
*AmICitedCMSApi* | [**createCmsContent**](docs/Api/AmICitedCMSApi.md#createcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content | Create Cms Content
*AmICitedCMSApi* | [**getCmsConnection**](docs/Api/AmICitedCMSApi.md#getcmsconnection) | **GET** /v2/amicited/cms/domains/{domain_id}/connection | Get Cms Connection
*AmICitedCMSApi* | [**getCmsContent**](docs/Api/AmICitedCMSApi.md#getcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/get | Get Cms Content
*AmICitedCMSApi* | [**listCmsContent**](docs/Api/AmICitedCMSApi.md#listcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/search | List Cms Content
*AmICitedCMSApi* | [**listCmsPostTypes**](docs/Api/AmICitedCMSApi.md#listcmsposttypes) | **GET** /v2/amicited/cms/domains/{domain_id}/post-types | List Cms Post Types
*AmICitedCMSApi* | [**listCmsTaxonomyTerms**](docs/Api/AmICitedCMSApi.md#listcmstaxonomyterms) | **POST** /v2/amicited/cms/domains/{domain_id}/taxonomy-terms | List Cms Taxonomy Terms
*AmICitedCMSApi* | [**publishCmsContent**](docs/Api/AmICitedCMSApi.md#publishcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/{external_id}/publish | Publish Cms Content
*AmICitedCMSApi* | [**setCmsSource**](docs/Api/AmICitedCMSApi.md#setcmssource) | **PUT** /v2/amicited/cms/domains/{domain_id}/source | Set Cms Source
*AmICitedCampaignDiagnosticsApi* | [**getCampaignDiagnostics**](docs/Api/AmICitedCampaignDiagnosticsApi.md#getcampaigndiagnostics) | **GET** /v2/amicited/campaign-diagnostics | Get Campaign Diagnostics
*AmICitedChatGPTAdsApi* | [**archiveChatgptAdsCustomAudience**](docs/Api/AmICitedChatGPTAdsApi.md#archivechatgptadscustomaudience) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/archive | Archive Chatgpt Ads Custom Audience
*AmICitedChatGPTAdsApi* | [**changeChatgptAdsCustomAudienceMembers**](docs/Api/AmICitedChatGPTAdsApi.md#changechatgptadscustomaudiencemembers) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/members | Change Chatgpt Ads Custom Audience Members
*AmICitedChatGPTAdsApi* | [**createChatgptAd**](docs/Api/AmICitedChatGPTAdsApi.md#createchatgptad) | **POST** /v2/amicited/chatgpt-platform/creatives | Create Chatgpt Ad
*AmICitedChatGPTAdsApi* | [**createChatgptAdGroup**](docs/Api/AmICitedChatGPTAdsApi.md#createchatgptadgroup) | **POST** /v2/amicited/chatgpt-platform/ad-groups | Create Chatgpt Ad Group
*AmICitedChatGPTAdsApi* | [**createChatgptAdsCampaign**](docs/Api/AmICitedChatGPTAdsApi.md#createchatgptadscampaign) | **POST** /v2/amicited/chatgpt-platform/campaigns | Create Chatgpt Ads Campaign
*AmICitedChatGPTAdsApi* | [**createChatgptAdsConversionsApiKey**](docs/Api/AmICitedChatGPTAdsApi.md#createchatgptadsconversionsapikey) | **POST** /v2/amicited/chatgpt-platform/conversions/api-keys | Create Chatgpt Ads Conversions Api Key
*AmICitedChatGPTAdsApi* | [**createChatgptAdsCustomAudience**](docs/Api/AmICitedChatGPTAdsApi.md#createchatgptadscustomaudience) | **POST** /v2/amicited/chatgpt-platform/audiences | Create Chatgpt Ads Custom Audience
*AmICitedChatGPTAdsApi* | [**createChatgptAdsEventSetting**](docs/Api/AmICitedChatGPTAdsApi.md#createchatgptadseventsetting) | **POST** /v2/amicited/chatgpt-platform/conversions/event-settings | Create Chatgpt Ads Event Setting
*AmICitedChatGPTAdsApi* | [**createChatgptAdsPixel**](docs/Api/AmICitedChatGPTAdsApi.md#createchatgptadspixel) | **POST** /v2/amicited/chatgpt-platform/conversions/pixels | Create Chatgpt Ads Pixel
*AmICitedChatGPTAdsApi* | [**getAdsSemanticMap**](docs/Api/AmICitedChatGPTAdsApi.md#getadssemanticmap) | **GET** /v2/amicited/chatgpt-platform/semantic-map | Get Ads Semantic Map
*AmICitedChatGPTAdsApi* | [**getAdsSemanticMapStatus**](docs/Api/AmICitedChatGPTAdsApi.md#getadssemanticmapstatus) | **GET** /v2/amicited/chatgpt-platform/semantic-map/status | Get Ads Semantic Map Status
*AmICitedChatGPTAdsApi* | [**getChatgptAdsBulkJob**](docs/Api/AmICitedChatGPTAdsApi.md#getchatgptadsbulkjob) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id} | Get Chatgpt Ads Bulk Job
*AmICitedChatGPTAdsApi* | [**getChatgptAdsConnection**](docs/Api/AmICitedChatGPTAdsApi.md#getchatgptadsconnection) | **GET** /v2/amicited/chatgpt-platform/connection | Get Chatgpt Ads Connection
*AmICitedChatGPTAdsApi* | [**getChatgptAdsCustomAudience**](docs/Api/AmICitedChatGPTAdsApi.md#getchatgptadscustomaudience) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id} | Get Chatgpt Ads Custom Audience
*AmICitedChatGPTAdsApi* | [**getChatgptAdsCustomAudienceOperation**](docs/Api/AmICitedChatGPTAdsApi.md#getchatgptadscustomaudienceoperation) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id}/operations/{operation_id} | Get Chatgpt Ads Custom Audience Operation
*AmICitedChatGPTAdsApi* | [**getChatgptAdsEntity**](docs/Api/AmICitedChatGPTAdsApi.md#getchatgptadsentity) | **GET** /v2/amicited/chatgpt-platform/{resource}/{resource_id} | Get Chatgpt Ads Entity
*AmICitedChatGPTAdsApi* | [**listChatgptAdGroups**](docs/Api/AmICitedChatGPTAdsApi.md#listchatgptadgroups) | **GET** /v2/amicited/chatgpt-platform/ad-groups | List Chatgpt Ad Groups
*AmICitedChatGPTAdsApi* | [**listChatgptAds**](docs/Api/AmICitedChatGPTAdsApi.md#listchatgptads) | **GET** /v2/amicited/chatgpt-platform/creatives | List Chatgpt Ads
*AmICitedChatGPTAdsApi* | [**listChatgptAdsBulkJobOperations**](docs/Api/AmICitedChatGPTAdsApi.md#listchatgptadsbulkjoboperations) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id}/operations | List Chatgpt Ads Bulk Job Operations
*AmICitedChatGPTAdsApi* | [**listChatgptAdsCampaigns**](docs/Api/AmICitedChatGPTAdsApi.md#listchatgptadscampaigns) | **GET** /v2/amicited/chatgpt-platform/campaigns | List Chatgpt Ads Campaigns
*AmICitedChatGPTAdsApi* | [**listChatgptAdsCustomAudiences**](docs/Api/AmICitedChatGPTAdsApi.md#listchatgptadscustomaudiences) | **GET** /v2/amicited/chatgpt-platform/audiences | List Chatgpt Ads Custom Audiences
*AmICitedChatGPTAdsApi* | [**listChatgptAdsEventSettings**](docs/Api/AmICitedChatGPTAdsApi.md#listchatgptadseventsettings) | **GET** /v2/amicited/chatgpt-platform/conversions/event-settings | List Chatgpt Ads Event Settings
*AmICitedChatGPTAdsApi* | [**listChatgptAdsRecentPixelEvents**](docs/Api/AmICitedChatGPTAdsApi.md#listchatgptadsrecentpixelevents) | **GET** /v2/amicited/chatgpt-platform/conversions/events | List Chatgpt Ads Recent Pixel Events
*AmICitedChatGPTAdsApi* | [**mergeChatgptAdsCustomAudiences**](docs/Api/AmICitedChatGPTAdsApi.md#mergechatgptadscustomaudiences) | **POST** /v2/amicited/chatgpt-platform/audiences/merge | Merge Chatgpt Ads Custom Audiences
*AmICitedChatGPTAdsApi* | [**previewChatgptAd**](docs/Api/AmICitedChatGPTAdsApi.md#previewchatgptad) | **POST** /v2/amicited/chatgpt-platform/ads/{ad_id}/preview | Preview Chatgpt Ad
*AmICitedChatGPTAdsApi* | [**queryChatgptAdsConversionInsights**](docs/Api/AmICitedChatGPTAdsApi.md#querychatgptadsconversioninsights) | **POST** /v2/amicited/chatgpt-platform/insights/conversions | Query Chatgpt Ads Conversion Insights
*AmICitedChatGPTAdsApi* | [**queryChatgptAdsInsights**](docs/Api/AmICitedChatGPTAdsApi.md#querychatgptadsinsights) | **POST** /v2/amicited/chatgpt-platform/insights | Query Chatgpt Ads Insights
*AmICitedChatGPTAdsApi* | [**regenerateAdsSemanticMap**](docs/Api/AmICitedChatGPTAdsApi.md#regenerateadssemanticmap) | **POST** /v2/amicited/chatgpt-platform/semantic-map/regenerate | Regenerate Ads Semantic Map
*AmICitedChatGPTAdsApi* | [**replaceChatgptAdsCustomAudienceMembers**](docs/Api/AmICitedChatGPTAdsApi.md#replacechatgptadscustomaudiencemembers) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/replace | Replace Chatgpt Ads Custom Audience Members
*AmICitedChatGPTAdsApi* | [**searchChatgptAdsLocations**](docs/Api/AmICitedChatGPTAdsApi.md#searchchatgptadslocations) | **GET** /v2/amicited/chatgpt-platform/locations | Search Chatgpt Ads Locations
*AmICitedChatGPTAdsApi* | [**sendChatgptAdsConversionEvents**](docs/Api/AmICitedChatGPTAdsApi.md#sendchatgptadsconversionevents) | **POST** /v2/amicited/chatgpt-platform/conversions/events | Send Chatgpt Ads Conversion Events
*AmICitedChatGPTAdsApi* | [**setChatgptAdsEntityStatus**](docs/Api/AmICitedChatGPTAdsApi.md#setchatgptadsentitystatus) | **POST** /v2/amicited/chatgpt-platform/{resource}/{resource_id}/status | Set Chatgpt Ads Entity Status
*AmICitedChatGPTAdsApi* | [**submitChatgptAdsBulkJob**](docs/Api/AmICitedChatGPTAdsApi.md#submitchatgptadsbulkjob) | **POST** /v2/amicited/chatgpt-platform/bulk-jobs | Submit Chatgpt Ads Bulk Job
*AmICitedChatGPTAdsApi* | [**suggestChatgptAdGroupHints**](docs/Api/AmICitedChatGPTAdsApi.md#suggestchatgptadgrouphints) | **GET** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/hint-suggestions | Suggest Chatgpt Ad Group Hints
*AmICitedChatGPTAdsApi* | [**updateChatgptAd**](docs/Api/AmICitedChatGPTAdsApi.md#updatechatgptad) | **POST** /v2/amicited/chatgpt-platform/creatives/{ad_id} | Update Chatgpt Ad
*AmICitedChatGPTAdsApi* | [**updateChatgptAdGroup**](docs/Api/AmICitedChatGPTAdsApi.md#updatechatgptadgroup) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id} | Update Chatgpt Ad Group
*AmICitedChatGPTAdsApi* | [**updateChatgptAdGroupContextHints**](docs/Api/AmICitedChatGPTAdsApi.md#updatechatgptadgroupcontexthints) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/context-hints | Update Chatgpt Ad Group Context Hints
*AmICitedChatGPTAdsApi* | [**updateChatgptAdsCampaign**](docs/Api/AmICitedChatGPTAdsApi.md#updatechatgptadscampaign) | **POST** /v2/amicited/chatgpt-platform/campaigns/{campaign_id} | Update Chatgpt Ads Campaign
*AmICitedChatGPTAdsApi* | [**updateChatgptAdsFeedProducts**](docs/Api/AmICitedChatGPTAdsApi.md#updatechatgptadsfeedproducts) | **PATCH** /v2/amicited/chatgpt-platform/feeds/{feed_id}/products | Update Chatgpt Ads Feed Products
*AmICitedChatGPTAdsApi* | [**uploadChatgptAdsCreative**](docs/Api/AmICitedChatGPTAdsApi.md#uploadchatgptadscreative) | **POST** /v2/amicited/chatgpt-platform/uploads | Upload Chatgpt Ads Creative
*AmICitedChatGPTAdsApi* | [**uploadChatgptAdsCustomAudienceFile**](docs/Api/AmICitedChatGPTAdsApi.md#uploadchatgptadscustomaudiencefile) | **POST** /v2/amicited/chatgpt-platform/audiences/upload | Upload Chatgpt Ads Custom Audience File
*AmICitedCompetitorsApi* | [**bulkCreateAmicitedCompetitors**](docs/Api/AmICitedCompetitorsApi.md#bulkcreateamicitedcompetitors) | **POST** /v2/amicited/competitors/bulk | Bulk Create Amicited Competitors
*AmICitedCompetitorsApi* | [**createAmicitedBrandOverride**](docs/Api/AmICitedCompetitorsApi.md#createamicitedbrandoverride) | **POST** /v2/amicited/domains/{domain_id}/brand-overrides | Create Amicited Brand Override
*AmICitedCompetitorsApi* | [**createAmicitedCompetitor**](docs/Api/AmICitedCompetitorsApi.md#createamicitedcompetitor) | **POST** /v2/amicited/competitors/create | Create Amicited Competitor
*AmICitedCompetitorsApi* | [**deleteAmicitedBrandOverride**](docs/Api/AmICitedCompetitorsApi.md#deleteamicitedbrandoverride) | **DELETE** /v2/amicited/domains/{domain_id}/brand-overrides/{override_id} | Delete Amicited Brand Override
*AmICitedCompetitorsApi* | [**deleteAmicitedCompetitor**](docs/Api/AmICitedCompetitorsApi.md#deleteamicitedcompetitor) | **DELETE** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Delete Amicited Competitor
*AmICitedCompetitorsApi* | [**listAmicitedBrandOverrides**](docs/Api/AmICitedCompetitorsApi.md#listamicitedbrandoverrides) | **GET** /v2/amicited/domains/{domain_id}/brand-overrides | List Amicited Brand Overrides
*AmICitedCompetitorsApi* | [**listAmicitedCompetitorCandidates**](docs/Api/AmICitedCompetitorsApi.md#listamicitedcompetitorcandidates) | **GET** /v2/amicited/competitors/candidates | List Amicited Competitor Candidates
*AmICitedCompetitorsApi* | [**listAmicitedCompetitors**](docs/Api/AmICitedCompetitorsApi.md#listamicitedcompetitors) | **GET** /v2/amicited/competitors | List Amicited Competitors
*AmICitedCompetitorsApi* | [**updateAmicitedCompetitor**](docs/Api/AmICitedCompetitorsApi.md#updateamicitedcompetitor) | **PUT** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Update Amicited Competitor
*AmICitedContentScoresApi* | [**exportContentScore**](docs/Api/AmICitedContentScoresApi.md#exportcontentscore) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/export | Export Content Score
*AmICitedContentScoresApi* | [**getContentScore**](docs/Api/AmICitedContentScoresApi.md#getcontentscore) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id} | Get Content Score
*AmICitedContentScoresApi* | [**getContentScoreSignals**](docs/Api/AmICitedContentScoresApi.md#getcontentscoresignals) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/signals | Get Content Score Signals
*AmICitedContentScoresApi* | [**listContentScores**](docs/Api/AmICitedContentScoresApi.md#listcontentscores) | **GET** /v2/amicited/domains/{domain_id}/content-scores | List Content Scores
*AmICitedContentScoresApi* | [**requestContentScore**](docs/Api/AmICitedContentScoresApi.md#requestcontentscore) | **POST** /v2/amicited/domains/{domain_id}/content-scores | Request Content Score
*AmICitedCrUXApi* | [**getDashboardSummary**](docs/Api/AmICitedCrUXApi.md#getdashboardsummary) | **GET** /v2/amicited/crux/dashboard-summary | Get Dashboard Summary
*AmICitedCrUXApi* | [**getDomainHistory**](docs/Api/AmICitedCrUXApi.md#getdomainhistory) | **GET** /v2/amicited/crux/domains/{domain_id}/history | Get Domain History
*AmICitedCrUXApi* | [**getDomainImportStatus**](docs/Api/AmICitedCrUXApi.md#getdomainimportstatus) | **GET** /v2/amicited/crux/domains/{domain_id}/import-status | Get Domain Import Status
*AmICitedCrUXApi* | [**getDomainPerformanceImpact**](docs/Api/AmICitedCrUXApi.md#getdomainperformanceimpact) | **GET** /v2/amicited/crux/domains/{domain_id}/performance-impact | Get Domain Performance Impact
*AmICitedCrUXApi* | [**getPromptPerformanceImpact**](docs/Api/AmICitedCrUXApi.md#getpromptperformanceimpact) | **GET** /v2/amicited/crux/prompts/{prompt_id}/performance-impact | Get Prompt Performance Impact
*AmICitedCrUXApi* | [**getUrlWebVitals**](docs/Api/AmICitedCrUXApi.md#geturlwebvitals) | **GET** /v2/amicited/crux/domains/{domain_id}/url-web-vitals | Get Url Web Vitals
*AmICitedCrUXApi* | [**triggerDomainImport**](docs/Api/AmICitedCrUXApi.md#triggerdomainimport) | **POST** /v2/amicited/crux/domains/{domain_id}/import | Trigger Domain Import
*AmICitedDashboardUsageApi* | [**reportDashboardUsage**](docs/Api/AmICitedDashboardUsageApi.md#reportdashboardusage) | **POST** /v2/amicited/dashboard/usage | Report Dashboard Usage
*AmICitedDataChatApi* | [**cancelAmicitedDataChat**](docs/Api/AmICitedDataChatApi.md#cancelamiciteddatachat) | **POST** /v2/amicited/data-chat/{session_id}/cancel | Cancel Amicited Data Chat
*AmICitedDataChatApi* | [**listAmicitedDataChatSessions**](docs/Api/AmICitedDataChatApi.md#listamiciteddatachatsessions) | **GET** /v2/amicited/data-chat/sessions | List Amicited Data Chat Sessions
*AmICitedDataChatApi* | [**pollAmicitedDataChat**](docs/Api/AmICitedDataChatApi.md#pollamiciteddatachat) | **POST** /v2/amicited/data-chat/{session_id}/events/{from_timestamp} | Poll Amicited Data Chat
*AmICitedDataChatApi* | [**startAmicitedDataChat**](docs/Api/AmICitedDataChatApi.md#startamiciteddatachat) | **POST** /v2/amicited/data-chat | Start Amicited Data Chat
*AmICitedDecayApi* | [**getDecayAttribution**](docs/Api/AmICitedDecayApi.md#getdecayattribution) | **GET** /v2/amicited/decay/attribution | Get Decay Attribution
*AmICitedDesktopApi* | [**reportDesktopUsage**](docs/Api/AmICitedDesktopApi.md#reportdesktopusage) | **POST** /v2/amicited/desktop/usage | Report Desktop Usage
*AmICitedDirectoriesApi* | [**getDirectoryTree**](docs/Api/AmICitedDirectoriesApi.md#getdirectorytree) | **GET** /v2/amicited/directories | Get Directory Tree
*AmICitedDomainsApi* | [**createAmicitedDomain**](docs/Api/AmICitedDomainsApi.md#createamiciteddomain) | **POST** /v2/amicited/domains | Create Amicited Domain
*AmICitedDomainsApi* | [**deleteAmicitedDomain**](docs/Api/AmICitedDomainsApi.md#deleteamiciteddomain) | **DELETE** /v2/amicited/domains/{domain_id} | Delete Amicited Domain
*AmICitedDomainsApi* | [**getAmicitedDomain**](docs/Api/AmICitedDomainsApi.md#getamiciteddomain) | **GET** /v2/amicited/domains/{domain_id} | Get Amicited Domain
*AmICitedDomainsApi* | [**listAmicitedDomains**](docs/Api/AmICitedDomainsApi.md#listamiciteddomains) | **GET** /v2/amicited/domains | List Amicited Domains
*AmICitedDomainsApi* | [**reactivateAmicitedDomain**](docs/Api/AmICitedDomainsApi.md#reactivateamiciteddomain) | **POST** /v2/amicited/domains/{domain_id}/reactivate | Reactivate Amicited Domain
*AmICitedDomainsApi* | [**updateAmicitedDomain**](docs/Api/AmICitedDomainsApi.md#updateamiciteddomain) | **PUT** /v2/amicited/domains/{domain_id} | Update Amicited Domain
*AmICitedEshopDiagnosticsApi* | [**getEshopDataHealth**](docs/Api/AmICitedEshopDiagnosticsApi.md#geteshopdatahealth) | **GET** /v2/amicited/eshop-diagnostics/data-health | Get Eshop Data Health
*AmICitedEshopDiagnosticsApi* | [**recheckEshopDataHealth**](docs/Api/AmICitedEshopDiagnosticsApi.md#recheckeshopdatahealth) | **POST** /v2/amicited/eshop-diagnostics/data-health/recheck | Recheck Eshop Data Health
*AmICitedEshopReportsApi* | [**createEshopSegmentDefinition**](docs/Api/AmICitedEshopReportsApi.md#createeshopsegmentdefinition) | **POST** /v2/amicited/eshop-reports/segments/definitions | Create Eshop Segment Definition
*AmICitedEshopReportsApi* | [**deleteEshopSegmentDefinition**](docs/Api/AmICitedEshopReportsApi.md#deleteeshopsegmentdefinition) | **DELETE** /v2/amicited/eshop-reports/segments/definitions/{definition_id} | Delete Eshop Segment Definition
*AmICitedEshopReportsApi* | [**exportEshopSegmentCustomers**](docs/Api/AmICitedEshopReportsApi.md#exporteshopsegmentcustomers) | **GET** /v2/amicited/eshop-reports/segment-customers/export | Export Eshop Segment Customers
*AmICitedEshopReportsApi* | [**getEshopAssortment**](docs/Api/AmICitedEshopReportsApi.md#geteshopassortment) | **GET** /v2/amicited/eshop-reports/assortment | Get Eshop Assortment
*AmICitedEshopReportsApi* | [**getEshopCacRoas**](docs/Api/AmICitedEshopReportsApi.md#geteshopcacroas) | **GET** /v2/amicited/eshop-reports/cac-roas | Get Eshop Cac Roas
*AmICitedEshopReportsApi* | [**getEshopCalendar**](docs/Api/AmICitedEshopReportsApi.md#geteshopcalendar) | **GET** /v2/amicited/eshop-reports/calendar | Get Eshop Calendar
*AmICitedEshopReportsApi* | [**getEshopCockpit**](docs/Api/AmICitedEshopReportsApi.md#geteshopcockpit) | **GET** /v2/amicited/eshop-reports/cockpit | Get Eshop Cockpit
*AmICitedEshopReportsApi* | [**getEshopCostMix**](docs/Api/AmICitedEshopReportsApi.md#geteshopcostmix) | **GET** /v2/amicited/eshop-reports/cost-mix | Get Eshop Cost Mix
*AmICitedEshopReportsApi* | [**getEshopCrossSource**](docs/Api/AmICitedEshopReportsApi.md#geteshopcrosssource) | **GET** /v2/amicited/eshop-reports/cross-source | Get Eshop Cross Source
*AmICitedEshopReportsApi* | [**getEshopCustomerDetail**](docs/Api/AmICitedEshopReportsApi.md#geteshopcustomerdetail) | **GET** /v2/amicited/eshop-reports/customer-detail | Get Eshop Customer Detail
*AmICitedEshopReportsApi* | [**getEshopEntryProduct**](docs/Api/AmICitedEshopReportsApi.md#geteshopentryproduct) | **GET** /v2/amicited/eshop-reports/entry-products | Get Eshop Entry Product
*AmICitedEshopReportsApi* | [**getEshopGeoProfitability**](docs/Api/AmICitedEshopReportsApi.md#geteshopgeoprofitability) | **GET** /v2/amicited/eshop-reports/geo-profitability | Get Eshop Geo Profitability
*AmICitedEshopReportsApi* | [**getEshopGeography**](docs/Api/AmICitedEshopReportsApi.md#geteshopgeography) | **GET** /v2/amicited/eshop-reports/geography | Get Eshop Geography
*AmICitedEshopReportsApi* | [**getEshopKpiDeck**](docs/Api/AmICitedEshopReportsApi.md#geteshopkpideck) | **GET** /v2/amicited/eshop-reports/kpis | Get Eshop Kpi Deck
*AmICitedEshopReportsApi* | [**getEshopLedger**](docs/Api/AmICitedEshopReportsApi.md#geteshopledger) | **GET** /v2/amicited/eshop-reports/ledger | Get Eshop Ledger
*AmICitedEshopReportsApi* | [**getEshopLtv**](docs/Api/AmICitedEshopReportsApi.md#geteshopltv) | **GET** /v2/amicited/eshop-reports/ltv | Get Eshop Ltv
*AmICitedEshopReportsApi* | [**getEshopMarketingAds**](docs/Api/AmICitedEshopReportsApi.md#geteshopmarketingads) | **GET** /v2/amicited/eshop-reports/marketing-ads | Get Eshop Marketing Ads
*AmICitedEshopReportsApi* | [**getEshopMaturation**](docs/Api/AmICitedEshopReportsApi.md#geteshopmaturation) | **GET** /v2/amicited/eshop-reports/maturation | Get Eshop Maturation
*AmICitedEshopReportsApi* | [**getEshopMetrics**](docs/Api/AmICitedEshopReportsApi.md#geteshopmetrics) | **GET** /v2/amicited/eshop-reports/metrics | Get Eshop Metrics
*AmICitedEshopReportsApi* | [**getEshopOperations**](docs/Api/AmICitedEshopReportsApi.md#geteshopoperations) | **GET** /v2/amicited/eshop-reports/operations | Get Eshop Operations
*AmICitedEshopReportsApi* | [**getEshopOrderMix**](docs/Api/AmICitedEshopReportsApi.md#geteshopordermix) | **GET** /v2/amicited/eshop-reports/order-mix | Get Eshop Order Mix
*AmICitedEshopReportsApi* | [**getEshopOverview**](docs/Api/AmICitedEshopReportsApi.md#geteshopoverview) | **GET** /v2/amicited/eshop-reports/overview | Get Eshop Overview
*AmICitedEshopReportsApi* | [**getEshopPageEconomics**](docs/Api/AmICitedEshopReportsApi.md#geteshoppageeconomics) | **GET** /v2/amicited/eshop-reports/page-economics | Get Eshop Page Economics
*AmICitedEshopReportsApi* | [**getEshopPreviews**](docs/Api/AmICitedEshopReportsApi.md#geteshoppreviews) | **GET** /v2/amicited/eshop-reports/previews | Get Eshop Previews
*AmICitedEshopReportsApi* | [**getEshopProductAffinity**](docs/Api/AmICitedEshopReportsApi.md#geteshopproductaffinity) | **GET** /v2/amicited/eshop-reports/product-affinity | Get Eshop Product Affinity
*AmICitedEshopReportsApi* | [**getEshopProductBundles**](docs/Api/AmICitedEshopReportsApi.md#geteshopproductbundles) | **GET** /v2/amicited/eshop-reports/product-bundles | Get Eshop Product Bundles
*AmICitedEshopReportsApi* | [**getEshopProductDetail**](docs/Api/AmICitedEshopReportsApi.md#geteshopproductdetail) | **GET** /v2/amicited/eshop-reports/product-detail | Get Eshop Product Detail
*AmICitedEshopReportsApi* | [**getEshopProductPriceSeries**](docs/Api/AmICitedEshopReportsApi.md#geteshopproductpriceseries) | **GET** /v2/amicited/eshop-reports/products/price-series | Get Eshop Product Price Series
*AmICitedEshopReportsApi* | [**getEshopProducts**](docs/Api/AmICitedEshopReportsApi.md#geteshopproducts) | **GET** /v2/amicited/eshop-reports/products | Get Eshop Products
*AmICitedEshopReportsApi* | [**getEshopReconciliation**](docs/Api/AmICitedEshopReportsApi.md#geteshopreconciliation) | **GET** /v2/amicited/eshop-reports/reconciliation | Get Eshop Reconciliation
*AmICitedEshopReportsApi* | [**getEshopRepeat**](docs/Api/AmICitedEshopReportsApi.md#geteshoprepeat) | **GET** /v2/amicited/eshop-reports/repeat | Get Eshop Repeat
*AmICitedEshopReportsApi* | [**getEshopReplenishment**](docs/Api/AmICitedEshopReportsApi.md#geteshopreplenishment) | **GET** /v2/amicited/eshop-reports/segments/replenishment | Get Eshop Replenishment
*AmICitedEshopReportsApi* | [**getEshopRetention**](docs/Api/AmICitedEshopReportsApi.md#geteshopretention) | **GET** /v2/amicited/eshop-reports/retention | Get Eshop Retention
*AmICitedEshopReportsApi* | [**getEshopSegmentCustomers**](docs/Api/AmICitedEshopReportsApi.md#geteshopsegmentcustomers) | **GET** /v2/amicited/eshop-reports/segment-customers | Get Eshop Segment Customers
*AmICitedEshopReportsApi* | [**getEshopSegmentDefinitionCustomers**](docs/Api/AmICitedEshopReportsApi.md#geteshopsegmentdefinitioncustomers) | **GET** /v2/amicited/eshop-reports/segments/definitions/{definition_id}/customers | Get Eshop Segment Definition Customers
*AmICitedEshopReportsApi* | [**getEshopSegmentTransitions**](docs/Api/AmICitedEshopReportsApi.md#geteshopsegmenttransitions) | **GET** /v2/amicited/eshop-reports/segments/transitions | Get Eshop Segment Transitions
*AmICitedEshopReportsApi* | [**getEshopSegments**](docs/Api/AmICitedEshopReportsApi.md#geteshopsegments) | **GET** /v2/amicited/eshop-reports/segments | Get Eshop Segments
*AmICitedEshopReportsApi* | [**getEshopSegmentsMatrix**](docs/Api/AmICitedEshopReportsApi.md#geteshopsegmentsmatrix) | **GET** /v2/amicited/eshop-reports/segments/matrix | Get Eshop Segments Matrix
*AmICitedEshopReportsApi* | [**getEshopSeries**](docs/Api/AmICitedEshopReportsApi.md#geteshopseries) | **GET** /v2/amicited/eshop-reports/series | Get Eshop Series
*AmICitedEshopReportsApi* | [**getEshopWeather**](docs/Api/AmICitedEshopReportsApi.md#geteshopweather) | **GET** /v2/amicited/eshop-reports/weather | Get Eshop Weather
*AmICitedEshopReportsApi* | [**listEshopSegmentDefinitions**](docs/Api/AmICitedEshopReportsApi.md#listeshopsegmentdefinitions) | **GET** /v2/amicited/eshop-reports/segments/definitions | List Eshop Segment Definitions
*AmICitedEshopReportsApi* | [**updateEshopSegmentDefinition**](docs/Api/AmICitedEshopReportsApi.md#updateeshopsegmentdefinition) | **PATCH** /v2/amicited/eshop-reports/segments/definitions/{definition_id} | Update Eshop Segment Definition
*AmICitedEshopSettingsApi* | [**clearMarketingChannelDays**](docs/Api/AmICitedEshopSettingsApi.md#clearmarketingchanneldays) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | Clear Marketing Channel Days
*AmICitedEshopSettingsApi* | [**deleteEshopCostInputs**](docs/Api/AmICitedEshopSettingsApi.md#deleteeshopcostinputs) | **DELETE** /v2/amicited/eshop-settings/cost-inputs/{effective_from} | Delete Eshop Cost Inputs
*AmICitedEshopSettingsApi* | [**deleteEshopCustomCost**](docs/Api/AmICitedEshopSettingsApi.md#deleteeshopcustomcost) | **DELETE** /v2/amicited/eshop-settings/custom-costs/{cost_id} | Delete Eshop Custom Cost
*AmICitedEshopSettingsApi* | [**deleteEshopProductCost**](docs/Api/AmICitedEshopSettingsApi.md#deleteeshopproductcost) | **DELETE** /v2/amicited/eshop-settings/product-costs/{effective_from} | Delete Eshop Product Cost
*AmICitedEshopSettingsApi* | [**deleteEshopProfitPlan**](docs/Api/AmICitedEshopSettingsApi.md#deleteeshopprofitplan) | **DELETE** /v2/amicited/eshop-settings/profit-plans/{period_start} | Delete Eshop Profit Plan
*AmICitedEshopSettingsApi* | [**deleteMarketingChannel**](docs/Api/AmICitedEshopSettingsApi.md#deletemarketingchannel) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id} | Delete Marketing Channel
*AmICitedEshopSettingsApi* | [**exportEshopCustomCosts**](docs/Api/AmICitedEshopSettingsApi.md#exporteshopcustomcosts) | **GET** /v2/amicited/eshop-settings/custom-costs/export | Export Eshop Custom Costs
*AmICitedEshopSettingsApi* | [**exportEshopProductCosts**](docs/Api/AmICitedEshopSettingsApi.md#exporteshopproductcosts) | **GET** /v2/amicited/eshop-settings/product-costs/export | Export Eshop Product Costs
*AmICitedEshopSettingsApi* | [**exportMarketingChannelDays**](docs/Api/AmICitedEshopSettingsApi.md#exportmarketingchanneldays) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/export | Export Marketing Channel Days
*AmICitedEshopSettingsApi* | [**getCurrentEshopProfitPlan**](docs/Api/AmICitedEshopSettingsApi.md#getcurrenteshopprofitplan) | **GET** /v2/amicited/eshop-settings/profit-plans/current | Get Current Eshop Profit Plan
*AmICitedEshopSettingsApi* | [**getEshopSettings**](docs/Api/AmICitedEshopSettingsApi.md#geteshopsettings) | **GET** /v2/amicited/eshop-settings | Get Eshop Settings
*AmICitedEshopSettingsApi* | [**importEshopCustomCosts**](docs/Api/AmICitedEshopSettingsApi.md#importeshopcustomcosts) | **POST** /v2/amicited/eshop-settings/custom-costs/import | Import Eshop Custom Costs
*AmICitedEshopSettingsApi* | [**importEshopProductCosts**](docs/Api/AmICitedEshopSettingsApi.md#importeshopproductcosts) | **POST** /v2/amicited/eshop-settings/product-costs/import | Import Eshop Product Costs
*AmICitedEshopSettingsApi* | [**importMarketingChannelDays**](docs/Api/AmICitedEshopSettingsApi.md#importmarketingchanneldays) | **POST** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/import | Import Marketing Channel Days
*AmICitedEshopSettingsApi* | [**importMarketingChannels**](docs/Api/AmICitedEshopSettingsApi.md#importmarketingchannels) | **POST** /v2/amicited/eshop-settings/marketing-channels/import | Import Marketing Channels
*AmICitedEshopSettingsApi* | [**listEshopCostInputs**](docs/Api/AmICitedEshopSettingsApi.md#listeshopcostinputs) | **GET** /v2/amicited/eshop-settings/cost-inputs | List Eshop Cost Inputs
*AmICitedEshopSettingsApi* | [**listEshopCostsInForce**](docs/Api/AmICitedEshopSettingsApi.md#listeshopcostsinforce) | **GET** /v2/amicited/eshop-settings/product-costs/current | List Eshop Costs In Force
*AmICitedEshopSettingsApi* | [**listEshopCostsOverlapping**](docs/Api/AmICitedEshopSettingsApi.md#listeshopcostsoverlapping) | **GET** /v2/amicited/eshop-settings/product-costs/history | List Eshop Costs Overlapping
*AmICitedEshopSettingsApi* | [**listEshopCurrencies**](docs/Api/AmICitedEshopSettingsApi.md#listeshopcurrencies) | **GET** /v2/amicited/eshop-settings/currencies | List Eshop Currencies
*AmICitedEshopSettingsApi* | [**listEshopCustomCosts**](docs/Api/AmICitedEshopSettingsApi.md#listeshopcustomcosts) | **GET** /v2/amicited/eshop-settings/custom-costs | List Eshop Custom Costs
*AmICitedEshopSettingsApi* | [**listEshopPaymentMap**](docs/Api/AmICitedEshopSettingsApi.md#listeshoppaymentmap) | **GET** /v2/amicited/eshop-settings/payment-map | List Eshop Payment Map
*AmICitedEshopSettingsApi* | [**listEshopProductCosts**](docs/Api/AmICitedEshopSettingsApi.md#listeshopproductcosts) | **GET** /v2/amicited/eshop-settings/product-costs | List Eshop Product Costs
*AmICitedEshopSettingsApi* | [**listEshopProfitPlans**](docs/Api/AmICitedEshopSettingsApi.md#listeshopprofitplans) | **GET** /v2/amicited/eshop-settings/profit-plans | List Eshop Profit Plans
*AmICitedEshopSettingsApi* | [**listEshopStatusMap**](docs/Api/AmICitedEshopSettingsApi.md#listeshopstatusmap) | **GET** /v2/amicited/eshop-settings/status-map | List Eshop Status Map
*AmICitedEshopSettingsApi* | [**listMarketingChannelDays**](docs/Api/AmICitedEshopSettingsApi.md#listmarketingchanneldays) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | List Marketing Channel Days
*AmICitedEshopSettingsApi* | [**listMarketingChannels**](docs/Api/AmICitedEshopSettingsApi.md#listmarketingchannels) | **GET** /v2/amicited/eshop-settings/marketing-channels | List Marketing Channels
*AmICitedEshopSettingsApi* | [**setEshopCustomerIdentity**](docs/Api/AmICitedEshopSettingsApi.md#seteshopcustomeridentity) | **PUT** /v2/amicited/eshop-settings/customer-identity | Set Eshop Customer Identity
*AmICitedEshopSettingsApi* | [**setEshopProductCost**](docs/Api/AmICitedEshopSettingsApi.md#seteshopproductcost) | **PUT** /v2/amicited/eshop-settings/product-costs/current | Set Eshop Product Cost
*AmICitedEshopSettingsApi* | [**setEshopProductCosts**](docs/Api/AmICitedEshopSettingsApi.md#seteshopproductcosts) | **PUT** /v2/amicited/eshop-settings/product-costs/current/batch | Set Eshop Product Costs
*AmICitedEshopSettingsApi* | [**updateEshopSettings**](docs/Api/AmICitedEshopSettingsApi.md#updateeshopsettings) | **PUT** /v2/amicited/eshop-settings | Update Eshop Settings
*AmICitedEshopSettingsApi* | [**upsertEshopCostInputs**](docs/Api/AmICitedEshopSettingsApi.md#upserteshopcostinputs) | **PUT** /v2/amicited/eshop-settings/cost-inputs | Upsert Eshop Cost Inputs
*AmICitedEshopSettingsApi* | [**upsertEshopCustomCost**](docs/Api/AmICitedEshopSettingsApi.md#upserteshopcustomcost) | **PUT** /v2/amicited/eshop-settings/custom-costs | Upsert Eshop Custom Cost
*AmICitedEshopSettingsApi* | [**upsertEshopPaymentMap**](docs/Api/AmICitedEshopSettingsApi.md#upserteshoppaymentmap) | **PUT** /v2/amicited/eshop-settings/payment-map | Upsert Eshop Payment Map
*AmICitedEshopSettingsApi* | [**upsertEshopProductCost**](docs/Api/AmICitedEshopSettingsApi.md#upserteshopproductcost) | **PUT** /v2/amicited/eshop-settings/product-costs | Upsert Eshop Product Cost
*AmICitedEshopSettingsApi* | [**upsertEshopProfitPlan**](docs/Api/AmICitedEshopSettingsApi.md#upserteshopprofitplan) | **PUT** /v2/amicited/eshop-settings/profit-plans | Upsert Eshop Profit Plan
*AmICitedEshopSettingsApi* | [**upsertEshopStatusMap**](docs/Api/AmICitedEshopSettingsApi.md#upserteshopstatusmap) | **PUT** /v2/amicited/eshop-settings/status-map | Upsert Eshop Status Map
*AmICitedEshopSettingsApi* | [**upsertMarketingChannel**](docs/Api/AmICitedEshopSettingsApi.md#upsertmarketingchannel) | **PUT** /v2/amicited/eshop-settings/marketing-channels | Upsert Marketing Channel
*AmICitedFreeToolsApi* | [**getAmicitedBrandVisibilityRun**](docs/Api/AmICitedFreeToolsApi.md#getamicitedbrandvisibilityrun) | **GET** /v2/amicited/free-tools/brand-visibility/runs/{run_id} | Get Amicited Brand Visibility Run
*AmICitedFreeToolsApi* | [**getAmicitedLlmsTxtRun**](docs/Api/AmICitedFreeToolsApi.md#getamicitedllmstxtrun) | **GET** /v2/amicited/free-tools/llms-txt/runs/{run_id} | Get Amicited Llms Txt Run
*AmICitedFreeToolsApi* | [**getAmicitedQueryFanoutRun**](docs/Api/AmICitedFreeToolsApi.md#getamicitedqueryfanoutrun) | **GET** /v2/amicited/free-tools/query-fanout/runs/{run_id} | Get Amicited Query Fanout Run
*AmICitedFreeToolsApi* | [**getAmicitedSiteHealthRun**](docs/Api/AmICitedFreeToolsApi.md#getamicitedsitehealthrun) | **GET** /v2/amicited/free-tools/site-health/runs/{run_id} | Get Amicited Site Health Run
*AmICitedFreeToolsApi* | [**getAmicitedWatermarkDetectionRun**](docs/Api/AmICitedFreeToolsApi.md#getamicitedwatermarkdetectionrun) | **GET** /v2/amicited/free-tools/watermark-detection/runs/{run_id} | Get Amicited Watermark Detection Run
*AmICitedFreeToolsApi* | [**getAmicitedWatermarkRemovalRun**](docs/Api/AmICitedFreeToolsApi.md#getamicitedwatermarkremovalrun) | **GET** /v2/amicited/free-tools/watermark-removal/runs/{run_id} | Get Amicited Watermark Removal Run
*AmICitedFreeToolsApi* | [**startAmicitedBrandVisibilityRun**](docs/Api/AmICitedFreeToolsApi.md#startamicitedbrandvisibilityrun) | **POST** /v2/amicited/free-tools/brand-visibility/runs | Start Amicited Brand Visibility Run
*AmICitedFreeToolsApi* | [**startAmicitedLlmsTxtRun**](docs/Api/AmICitedFreeToolsApi.md#startamicitedllmstxtrun) | **POST** /v2/amicited/free-tools/llms-txt/runs | Start Amicited Llms Txt Run
*AmICitedFreeToolsApi* | [**startAmicitedQueryFanoutRun**](docs/Api/AmICitedFreeToolsApi.md#startamicitedqueryfanoutrun) | **POST** /v2/amicited/free-tools/query-fanout/runs | Start Amicited Query Fanout Run
*AmICitedFreeToolsApi* | [**startAmicitedSiteHealthRun**](docs/Api/AmICitedFreeToolsApi.md#startamicitedsitehealthrun) | **POST** /v2/amicited/free-tools/site-health/runs | Start Amicited Site Health Run
*AmICitedFreeToolsApi* | [**startAmicitedWatermarkDetectionRun**](docs/Api/AmICitedFreeToolsApi.md#startamicitedwatermarkdetectionrun) | **POST** /v2/amicited/free-tools/watermark-detection/runs | Start Amicited Watermark Detection Run
*AmICitedFreeToolsApi* | [**startAmicitedWatermarkRemovalRun**](docs/Api/AmICitedFreeToolsApi.md#startamicitedwatermarkremovalrun) | **POST** /v2/amicited/free-tools/watermark-removal/runs | Start Amicited Watermark Removal Run
*AmICitedGA4ReportsApi* | [**getAcquisitionQueries**](docs/Api/AmICitedGA4ReportsApi.md#getacquisitionqueries) | **GET** /v2/amicited/ga4-reports/acquisition-revenue/queries | Get Acquisition Queries
*AmICitedGA4ReportsApi* | [**getAcquisitionRevenue**](docs/Api/AmICitedGA4ReportsApi.md#getacquisitionrevenue) | **GET** /v2/amicited/ga4-reports/acquisition-revenue | Get Acquisition Revenue
*AmICitedGA4ReportsApi* | [**getCampaignPerformanceTimeSeries**](docs/Api/AmICitedGA4ReportsApi.md#getcampaignperformancetimeseries) | **GET** /v2/amicited/ga4-reports/campaign-performance/time-series | Get Campaign Performance Time Series
*AmICitedGA4ReportsApi* | [**getConversionsLocationTimeSeries**](docs/Api/AmICitedGA4ReportsApi.md#getconversionslocationtimeseries) | **GET** /v2/amicited/ga4-reports/conversions-location/time-series | Get Conversions Location Time Series
*AmICitedGA4ReportsApi* | [**getGa4Attribution**](docs/Api/AmICitedGA4ReportsApi.md#getga4attribution) | **GET** /v2/amicited/ga4-reports/attribution | Get Ga4 Attribution
*AmICitedGA4ReportsApi* | [**getGa4CampaignPerformance**](docs/Api/AmICitedGA4ReportsApi.md#getga4campaignperformance) | **GET** /v2/amicited/ga4-reports/campaign-performance | Get Ga4 Campaign Performance
*AmICitedGA4ReportsApi* | [**getGa4ConversionsLocation**](docs/Api/AmICitedGA4ReportsApi.md#getga4conversionslocation) | **GET** /v2/amicited/ga4-reports/conversions-location | Get Ga4 Conversions Location
*AmICitedGA4ReportsApi* | [**getGa4LandingPages**](docs/Api/AmICitedGA4ReportsApi.md#getga4landingpages) | **GET** /v2/amicited/ga4-reports/landing-pages | Get Ga4 Landing Pages
*AmICitedGA4ReportsApi* | [**getLandingPageTimeSeries**](docs/Api/AmICitedGA4ReportsApi.md#getlandingpagetimeseries) | **GET** /v2/amicited/ga4-reports/landing-pages/time-series | Get Landing Page Time Series
*AmICitedGA4SettingsApi* | [**createIdentitySpace**](docs/Api/AmICitedGA4SettingsApi.md#createidentityspace) | **POST** /v2/amicited/identity-spaces | Create Identity Space
*AmICitedGA4SettingsApi* | [**deleteIdentitySpace**](docs/Api/AmICitedGA4SettingsApi.md#deleteidentityspace) | **DELETE** /v2/amicited/identity-spaces/{space_id} | Delete Identity Space
*AmICitedGA4SettingsApi* | [**getGa4CleansingDiagnostics**](docs/Api/AmICitedGA4SettingsApi.md#getga4cleansingdiagnostics) | **GET** /v2/amicited/ga4-cleansing-rules/diagnostics | Get Ga4 Cleansing Diagnostics
*AmICitedGA4SettingsApi* | [**getGa4CleansingRules**](docs/Api/AmICitedGA4SettingsApi.md#getga4cleansingrules) | **GET** /v2/amicited/ga4-cleansing-rules | Get Ga4 Cleansing Rules
*AmICitedGA4SettingsApi* | [**getGa4Settings**](docs/Api/AmICitedGA4SettingsApi.md#getga4settings) | **GET** /v2/amicited/ga4-settings | Get Ga4 Settings
*AmICitedGA4SettingsApi* | [**getIdentitySpace**](docs/Api/AmICitedGA4SettingsApi.md#getidentityspace) | **GET** /v2/amicited/identity-spaces/{space_id} | Get Identity Space
*AmICitedGA4SettingsApi* | [**listIdentitySpaces**](docs/Api/AmICitedGA4SettingsApi.md#listidentityspaces) | **GET** /v2/amicited/identity-spaces | List Identity Spaces
*AmICitedGA4SettingsApi* | [**replaceGa4CleansingRules**](docs/Api/AmICitedGA4SettingsApi.md#replacega4cleansingrules) | **PUT** /v2/amicited/ga4-cleansing-rules | Replace Ga4 Cleansing Rules
*AmICitedGA4SettingsApi* | [**updateGa4Settings**](docs/Api/AmICitedGA4SettingsApi.md#updatega4settings) | **PUT** /v2/amicited/ga4-settings | Update Ga4 Settings
*AmICitedGA4SettingsApi* | [**updateIdentitySpace**](docs/Api/AmICitedGA4SettingsApi.md#updateidentityspace) | **PATCH** /v2/amicited/identity-spaces/{space_id} | Update Identity Space
*AmICitedGooglePPCApi* | [**getGooglePpcCampaigns**](docs/Api/AmICitedGooglePPCApi.md#getgoogleppccampaigns) | **GET** /v2/amicited/google-ppc-platform/campaigns | Get Google Ppc Campaigns
*AmICitedGooglePPCApi* | [**getGooglePpcCountries**](docs/Api/AmICitedGooglePPCApi.md#getgoogleppccountries) | **GET** /v2/amicited/google-ppc-platform/countries | Get Google Ppc Countries
*AmICitedGooglePPCApi* | [**getGooglePpcDevices**](docs/Api/AmICitedGooglePPCApi.md#getgoogleppcdevices) | **GET** /v2/amicited/google-ppc-platform/devices | Get Google Ppc Devices
*AmICitedGooglePPCApi* | [**getGooglePpcKeywordGraph**](docs/Api/AmICitedGooglePPCApi.md#getgoogleppckeywordgraph) | **GET** /v2/amicited/google-ppc-platform/keyword-graph | Get Google Ppc Keyword Graph
*AmICitedGooglePPCApi* | [**getGooglePpcKeywords**](docs/Api/AmICitedGooglePPCApi.md#getgoogleppckeywords) | **GET** /v2/amicited/google-ppc-platform/keywords | Get Google Ppc Keywords
*AmICitedGooglePPCApi* | [**getGooglePpcOverview**](docs/Api/AmICitedGooglePPCApi.md#getgoogleppcoverview) | **GET** /v2/amicited/google-ppc-platform/overview | Get Google Ppc Overview
*AmICitedGooglePPCApi* | [**getGooglePpcSearchTerms**](docs/Api/AmICitedGooglePPCApi.md#getgoogleppcsearchterms) | **GET** /v2/amicited/google-ppc-platform/search-terms | Get Google Ppc Search Terms
*AmICitedGoogleSearchConsoleApi* | [**deleteGscSitemap**](docs/Api/AmICitedGoogleSearchConsoleApi.md#deletegscsitemap) | **DELETE** /v2/amicited/google-search-platform/sitemaps | Delete Gsc Sitemap
*AmICitedGoogleSearchConsoleApi* | [**getGscAdvancedReport**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgscadvancedreport) | **GET** /v2/amicited/google-search-platform/advanced | Get Gsc Advanced Report
*AmICitedGoogleSearchConsoleApi* | [**getGscCountries**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgsccountries) | **GET** /v2/amicited/google-search-platform/countries | Get Gsc Countries
*AmICitedGoogleSearchConsoleApi* | [**getGscCountryInsights**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgsccountryinsights) | **GET** /v2/amicited/google-search-platform/countries/insights | Get Gsc Country Insights
*AmICitedGoogleSearchConsoleApi* | [**getGscDevices**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgscdevices) | **GET** /v2/amicited/google-search-platform/devices | Get Gsc Devices
*AmICitedGoogleSearchConsoleApi* | [**getGscDirectories**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgscdirectories) | **GET** /v2/amicited/google-search-platform/directories | Get Gsc Directories
*AmICitedGoogleSearchConsoleApi* | [**getGscHourlyInsight**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgschourlyinsight) | **GET** /v2/amicited/google-search-platform/hourly-insights | Get Gsc Hourly Insight
*AmICitedGoogleSearchConsoleApi* | [**getGscIndexCoverage**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgscindexcoverage) | **GET** /v2/amicited/google-search-platform/index-coverage | Get Gsc Index Coverage
*AmICitedGoogleSearchConsoleApi* | [**getGscOverview**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgscoverview) | **GET** /v2/amicited/google-search-platform/overview | Get Gsc Overview
*AmICitedGoogleSearchConsoleApi* | [**getGscPages**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgscpages) | **GET** /v2/amicited/google-search-platform/pages | Get Gsc Pages
*AmICitedGoogleSearchConsoleApi* | [**getGscQueries**](docs/Api/AmICitedGoogleSearchConsoleApi.md#getgscqueries) | **GET** /v2/amicited/google-search-platform/queries | Get Gsc Queries
*AmICitedGoogleSearchConsoleApi* | [**inspectGscUrl**](docs/Api/AmICitedGoogleSearchConsoleApi.md#inspectgscurl) | **POST** /v2/amicited/google-search-platform/url-inspection | Inspect Gsc Url
*AmICitedGoogleSearchConsoleApi* | [**listGscSitemaps**](docs/Api/AmICitedGoogleSearchConsoleApi.md#listgscsitemaps) | **GET** /v2/amicited/google-search-platform/sitemaps | List Gsc Sitemaps
*AmICitedGoogleSearchConsoleApi* | [**requestGscIndexing**](docs/Api/AmICitedGoogleSearchConsoleApi.md#requestgscindexing) | **POST** /v2/amicited/google-search-platform/indexing | Request Gsc Indexing
*AmICitedGoogleSearchConsoleApi* | [**requestGscIndexingBatch**](docs/Api/AmICitedGoogleSearchConsoleApi.md#requestgscindexingbatch) | **POST** /v2/amicited/google-search-platform/indexing/batch | Request Gsc Indexing Batch
*AmICitedGoogleSearchConsoleApi* | [**setGscAutoIndexing**](docs/Api/AmICitedGoogleSearchConsoleApi.md#setgscautoindexing) | **PATCH** /v2/amicited/google-search-platform/auto-indexing | Set Gsc Auto Indexing
*AmICitedGoogleSearchConsoleApi* | [**submitGscSitemap**](docs/Api/AmICitedGoogleSearchConsoleApi.md#submitgscsitemap) | **POST** /v2/amicited/google-search-platform/sitemaps | Submit Gsc Sitemap
*AmICitedGoogleSearchConsoleApi* | [**validateGscUrlSchema**](docs/Api/AmICitedGoogleSearchConsoleApi.md#validategscurlschema) | **POST** /v2/amicited/google-search-platform/schema-validation | Validate Gsc Url Schema
*AmICitedImagesApi* | [**generateAmicitedImages**](docs/Api/AmICitedImagesApi.md#generateamicitedimages) | **POST** /v2/amicited/images/generate | Generate Amicited Images
*AmICitedImportantEventsApi* | [**getImportantEventCountries**](docs/Api/AmICitedImportantEventsApi.md#getimportanteventcountries) | **GET** /v2/amicited/important-events/countries | Get Important Event Countries
*AmICitedImportantEventsApi* | [**getImportantEventImpact**](docs/Api/AmICitedImportantEventsApi.md#getimportanteventimpact) | **GET** /v2/amicited/important-events/impact | Get Important Event Impact
*AmICitedImportantEventsApi* | [**getImportantEventImpactBatch**](docs/Api/AmICitedImportantEventsApi.md#getimportanteventimpactbatch) | **GET** /v2/amicited/important-events/impact/batch | Get Important Event Impact Batch
*AmICitedImportantEventsApi* | [**getImportantEventImpactMetrics**](docs/Api/AmICitedImportantEventsApi.md#getimportanteventimpactmetrics) | **GET** /v2/amicited/important-events/impact/metrics | Get Important Event Impact Metrics
*AmICitedImportantEventsApi* | [**getImportantEventProfile**](docs/Api/AmICitedImportantEventsApi.md#getimportanteventprofile) | **GET** /v2/amicited/important-events/profile | Get Important Event Profile
*AmICitedImportantEventsApi* | [**getImportantEvents**](docs/Api/AmICitedImportantEventsApi.md#getimportantevents) | **GET** /v2/amicited/important-events | Get Important Events
*AmICitedImportantEventsApi* | [**updateImportantEventProfile**](docs/Api/AmICitedImportantEventsApi.md#updateimportanteventprofile) | **PUT** /v2/amicited/important-events/profile | Update Important Event Profile
*AmICitedInboxApi* | [**getUnreadCount**](docs/Api/AmICitedInboxApi.md#getunreadcount) | **GET** /v2/amicited/inbox/unread-count | Get Unread Count
*AmICitedInboxApi* | [**getWorkspaceUnreadCount**](docs/Api/AmICitedInboxApi.md#getworkspaceunreadcount) | **GET** /v2/amicited/inbox/workspace/unread-count | Get Workspace Unread Count
*AmICitedInboxApi* | [**listInboxEntries**](docs/Api/AmICitedInboxApi.md#listinboxentries) | **GET** /v2/amicited/inbox | List Inbox Entries
*AmICitedInboxApi* | [**listWorkspaceInboxEntries**](docs/Api/AmICitedInboxApi.md#listworkspaceinboxentries) | **GET** /v2/amicited/inbox/workspace | List Workspace Inbox Entries
*AmICitedInboxApi* | [**markAmicitedInboxAllRead**](docs/Api/AmICitedInboxApi.md#markamicitedinboxallread) | **POST** /v2/amicited/inbox/read-all | Mark Amicited Inbox All Read
*AmICitedInboxApi* | [**markAmicitedInboxEntryRead**](docs/Api/AmICitedInboxApi.md#markamicitedinboxentryread) | **POST** /v2/amicited/inbox/{entry_id}/read | Mark Amicited Inbox Entry Read
*AmICitedInboxApi* | [**markKindsRead**](docs/Api/AmICitedInboxApi.md#markkindsread) | **POST** /v2/amicited/inbox/read-kinds | Mark Kinds Read
*AmICitedInboxApi* | [**markWorkspaceAllRead**](docs/Api/AmICitedInboxApi.md#markworkspaceallread) | **POST** /v2/amicited/inbox/workspace/read-all | Mark Workspace All Read
*AmICitedInstagramApi* | [**getInstagramReport**](docs/Api/AmICitedInstagramApi.md#getinstagramreport) | **GET** /v2/amicited/social-insights/report | Get Instagram Report
*AmICitedIssuesApi* | [**listIssues**](docs/Api/AmICitedIssuesApi.md#listissues) | **GET** /v2/amicited/issues | List Issues
*AmICitedIssuesApi* | [**setIssueStatus**](docs/Api/AmICitedIssuesApi.md#setissuestatus) | **PATCH** /v2/amicited/issues/{issue_id} | Set Issue Status
*AmICitedIssuesApi* | [**startIssueScan**](docs/Api/AmICitedIssuesApi.md#startissuescan) | **POST** /v2/amicited/issues/scan | Start Issue Scan
*AmICitedIssuesApi* | [**turnOnWeeklyAgent**](docs/Api/AmICitedIssuesApi.md#turnonweeklyagent) | **POST** /v2/amicited/issues/weekly-agent | Turn On Weekly Agent
*AmICitedKeywordListsApi* | [**addKeywordsToList**](docs/Api/AmICitedKeywordListsApi.md#addkeywordstolist) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords | Add Keywords To List
*AmICitedKeywordListsApi* | [**createKeywordList**](docs/Api/AmICitedKeywordListsApi.md#createkeywordlist) | **POST** /v2/amicited/keyword-lists | Create Keyword List
*AmICitedKeywordListsApi* | [**deleteKeywordList**](docs/Api/AmICitedKeywordListsApi.md#deletekeywordlist) | **DELETE** /v2/amicited/keyword-lists/{list_id} | Delete Keyword List
*AmICitedKeywordListsApi* | [**getKeywordList**](docs/Api/AmICitedKeywordListsApi.md#getkeywordlist) | **GET** /v2/amicited/keyword-lists/{list_id} | Get Keyword List
*AmICitedKeywordListsApi* | [**listKeywordLists**](docs/Api/AmICitedKeywordListsApi.md#listkeywordlists) | **GET** /v2/amicited/keyword-lists | List Keyword Lists
*AmICitedKeywordListsApi* | [**removeKeywordsFromList**](docs/Api/AmICitedKeywordListsApi.md#removekeywordsfromlist) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords/remove | Remove Keywords From List
*AmICitedKeywordListsApi* | [**updateKeywordList**](docs/Api/AmICitedKeywordListsApi.md#updatekeywordlist) | **PATCH** /v2/amicited/keyword-lists/{list_id} | Update Keyword List
*AmICitedKeywordPlannerApi* | [**discoverKeywordIdeas**](docs/Api/AmICitedKeywordPlannerApi.md#discoverkeywordideas) | **POST** /v2/amicited/keyword-planner/ideas | Discover Keyword Ideas
*AmICitedKeywordPlannerApi* | [**getKeywordPlannerDemand**](docs/Api/AmICitedKeywordPlannerApi.md#getkeywordplannerdemand) | **POST** /v2/amicited/keyword-planner/demand | Get Keyword Planner Demand
*AmICitedKeywordPlannerApi* | [**getKeywordPlannerStatus**](docs/Api/AmICitedKeywordPlannerApi.md#getkeywordplannerstatus) | **GET** /v2/amicited/keyword-planner/status | Get Keyword Planner Status
*AmICitedKeywordPlannerApi* | [**getPromptKeywordResearch**](docs/Api/AmICitedKeywordPlannerApi.md#getpromptkeywordresearch) | **GET** /v2/amicited/keyword-planner/prompt-research | Get Prompt Keyword Research
*AmICitedKeywordPlannerApi* | [**researchPromptKeywords**](docs/Api/AmICitedKeywordPlannerApi.md#researchpromptkeywords) | **POST** /v2/amicited/keyword-planner/prompt-research | Research Prompt Keywords
*AmICitedKeywordResearchApi* | [**getKeywordResearchHistoryItem**](docs/Api/AmICitedKeywordResearchApi.md#getkeywordresearchhistoryitem) | **GET** /v2/amicited/keyword-research/history/{search_id} | Get Keyword Research History Item
*AmICitedKeywordResearchApi* | [**listKeywordResearchHistory**](docs/Api/AmICitedKeywordResearchApi.md#listkeywordresearchhistory) | **GET** /v2/amicited/keyword-research/history | List Keyword Research History
*AmICitedKeywordResearchApi* | [**searchKeywords**](docs/Api/AmICitedKeywordResearchApi.md#searchkeywords) | **POST** /v2/amicited/keyword-research/search | Search Keywords
*AmICitedKeywordResearchApi* | [**suggestSeedKeywords**](docs/Api/AmICitedKeywordResearchApi.md#suggestseedkeywords) | **POST** /v2/amicited/keyword-research/seed-suggestions | Suggest Seed Keywords
*AmICitedKeywordsApi* | [**aiKeywordSearchVolume**](docs/Api/AmICitedKeywordsApi.md#aikeywordsearchvolume) | **POST** /v2/amicited/keywords/ai-search-volume | Ai Keyword Search Volume
*AmICitedKeywordsApi* | [**getAiKeywordSearchVolume**](docs/Api/AmICitedKeywordsApi.md#getaikeywordsearchvolume) | **GET** /v2/amicited/keywords/ai-search-volume/{request_id} | Get Ai Keyword Search Volume
*AmICitedKeywordsApi* | [**getUnifiedKeywords**](docs/Api/AmICitedKeywordsApi.md#getunifiedkeywords) | **GET** /v2/amicited/keywords/unified | Get Unified Keywords
*AmICitedKeywordsApi* | [**rankedKeywordsForUrl**](docs/Api/AmICitedKeywordsApi.md#rankedkeywordsforurl) | **POST** /v2/amicited/keywords/ranked-for-url | Ranked Keywords For Url
*AmICitedLinkBuildingApi* | [**applyNow**](docs/Api/AmICitedLinkBuildingApi.md#applynow) | **POST** /v2/amicited/domains/{domain_id}/link-building/apply | Apply Now
*AmICitedLinkBuildingApi* | [**createRule**](docs/Api/AmICitedLinkBuildingApi.md#createrule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules | Create Rule
*AmICitedLinkBuildingApi* | [**deleteRule**](docs/Api/AmICitedLinkBuildingApi.md#deleterule) | **DELETE** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Delete Rule
*AmICitedLinkBuildingApi* | [**deleteRulesBulk**](docs/Api/AmICitedLinkBuildingApi.md#deleterulesbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-delete | Delete Rules Bulk
*AmICitedLinkBuildingApi* | [**disableSuggestion**](docs/Api/AmICitedLinkBuildingApi.md#disablesuggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/disable | Disable Suggestion
*AmICitedLinkBuildingApi* | [**enableSuggestion**](docs/Api/AmICitedLinkBuildingApi.md#enablesuggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/enable | Enable Suggestion
*AmICitedLinkBuildingApi* | [**exportPlacements**](docs/Api/AmICitedLinkBuildingApi.md#exportplacements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements/export | Export Placements
*AmICitedLinkBuildingApi* | [**exportRules**](docs/Api/AmICitedLinkBuildingApi.md#exportrules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/export | Export Rules
*AmICitedLinkBuildingApi* | [**exportRuns**](docs/Api/AmICitedLinkBuildingApi.md#exportruns) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs/export | Export Runs
*AmICitedLinkBuildingApi* | [**exportSuggestions**](docs/Api/AmICitedLinkBuildingApi.md#exportsuggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/export | Export Suggestions
*AmICitedLinkBuildingApi* | [**generateNow**](docs/Api/AmICitedLinkBuildingApi.md#generatenow) | **POST** /v2/amicited/domains/{domain_id}/link-building/generate | Generate Now
*AmICitedLinkBuildingApi* | [**getCapacity**](docs/Api/AmICitedLinkBuildingApi.md#getcapacity) | **GET** /v2/amicited/domains/{domain_id}/link-building/capacity | Get Capacity
*AmICitedLinkBuildingApi* | [**getRule**](docs/Api/AmICitedLinkBuildingApi.md#getrule) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Get Rule
*AmICitedLinkBuildingApi* | [**getSettings**](docs/Api/AmICitedLinkBuildingApi.md#getsettings) | **GET** /v2/amicited/domains/{domain_id}/link-building/settings | Get Settings
*AmICitedLinkBuildingApi* | [**importRulesCsv**](docs/Api/AmICitedLinkBuildingApi.md#importrulescsv) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/import | Import Rules Csv
*AmICitedLinkBuildingApi* | [**listLocales**](docs/Api/AmICitedLinkBuildingApi.md#listlocales) | **GET** /v2/amicited/domains/{domain_id}/link-building/locales | List Locales
*AmICitedLinkBuildingApi* | [**listPlacements**](docs/Api/AmICitedLinkBuildingApi.md#listplacements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements | List Placements
*AmICitedLinkBuildingApi* | [**listRules**](docs/Api/AmICitedLinkBuildingApi.md#listrules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules | List Rules
*AmICitedLinkBuildingApi* | [**listRuns**](docs/Api/AmICitedLinkBuildingApi.md#listruns) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs | List Runs
*AmICitedLinkBuildingApi* | [**listSuggestions**](docs/Api/AmICitedLinkBuildingApi.md#listsuggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions | List Suggestions
*AmICitedLinkBuildingApi* | [**pauseRule**](docs/Api/AmICitedLinkBuildingApi.md#pauserule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/pause | Pause Rule
*AmICitedLinkBuildingApi* | [**previewUrl**](docs/Api/AmICitedLinkBuildingApi.md#previewurl) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/preview | Preview Url
*AmICitedLinkBuildingApi* | [**refreshPageSuggestions**](docs/Api/AmICitedLinkBuildingApi.md#refreshpagesuggestions) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/pages/refresh | Refresh Page Suggestions
*AmICitedLinkBuildingApi* | [**removeAll**](docs/Api/AmICitedLinkBuildingApi.md#removeall) | **POST** /v2/amicited/domains/{domain_id}/link-building/remove | Remove All
*AmICitedLinkBuildingApi* | [**resumeRule**](docs/Api/AmICitedLinkBuildingApi.md#resumerule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/resume | Resume Rule
*AmICitedLinkBuildingApi* | [**setRulesLocaleBulk**](docs/Api/AmICitedLinkBuildingApi.md#setruleslocalebulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-locale | Set Rules Locale Bulk
*AmICitedLinkBuildingApi* | [**setRulesPriorityBulk**](docs/Api/AmICitedLinkBuildingApi.md#setrulesprioritybulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-priority | Set Rules Priority Bulk
*AmICitedLinkBuildingApi* | [**setRulesStatusBulk**](docs/Api/AmICitedLinkBuildingApi.md#setrulesstatusbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-status | Set Rules Status Bulk
*AmICitedLinkBuildingApi* | [**setSuggestionsEnabledBulk**](docs/Api/AmICitedLinkBuildingApi.md#setsuggestionsenabledbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/bulk-enabled | Set Suggestions Enabled Bulk
*AmICitedLinkBuildingApi* | [**updateRule**](docs/Api/AmICitedLinkBuildingApi.md#updaterule) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Update Rule
*AmICitedLinkBuildingApi* | [**updateSettings**](docs/Api/AmICitedLinkBuildingApi.md#updatesettings) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/settings | Update Settings
*AmICitedLinkExchangeApi* | [**analyseLinkOfferSource**](docs/Api/AmICitedLinkExchangeApi.md#analyselinkoffersource) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/analyse-source | Analyse Link Offer Source
*AmICitedLinkExchangeApi* | [**appendLinkPartnerDomains**](docs/Api/AmICitedLinkExchangeApi.md#appendlinkpartnerdomains) | **POST** /v2/amicited/link-partners/{partner_id}/offered-domains | Append Link Partner Domains
*AmICitedLinkExchangeApi* | [**appendLinkPublicProfileDomains**](docs/Api/AmICitedLinkExchangeApi.md#appendlinkpublicprofiledomains) | **POST** /v2/amicited/link-partners/public-profile/offered-domains | Append Link Public Profile Domains
*AmICitedLinkExchangeApi* | [**createFirstLinkTarget**](docs/Api/AmICitedLinkExchangeApi.md#createfirstlinktarget) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets/first | Create First Link Target
*AmICitedLinkExchangeApi* | [**createLinkPartner**](docs/Api/AmICitedLinkExchangeApi.md#createlinkpartner) | **POST** /v2/amicited/link-partners | Create Link Partner
*AmICitedLinkExchangeApi* | [**createLinkPublicProfile**](docs/Api/AmICitedLinkExchangeApi.md#createlinkpublicprofile) | **POST** /v2/amicited/link-partners/public-profile | Create Link Public Profile
*AmICitedLinkExchangeApi* | [**createLinkTarget**](docs/Api/AmICitedLinkExchangeApi.md#createlinktarget) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets | Create Link Target
*AmICitedLinkExchangeApi* | [**deleteLinkPartner**](docs/Api/AmICitedLinkExchangeApi.md#deletelinkpartner) | **DELETE** /v2/amicited/link-partners/{partner_id} | Delete Link Partner
*AmICitedLinkExchangeApi* | [**deleteLinkPartnerDomain**](docs/Api/AmICitedLinkExchangeApi.md#deletelinkpartnerdomain) | **DELETE** /v2/amicited/link-partners/{partner_id}/offered-domains/{domain} | Delete Link Partner Domain
*AmICitedLinkExchangeApi* | [**deleteLinkPublicProfile**](docs/Api/AmICitedLinkExchangeApi.md#deletelinkpublicprofile) | **DELETE** /v2/amicited/link-partners/public-profile | Delete Link Public Profile
*AmICitedLinkExchangeApi* | [**deleteLinkTarget**](docs/Api/AmICitedLinkExchangeApi.md#deletelinktarget) | **DELETE** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Delete Link Target
*AmICitedLinkExchangeApi* | [**evaluateLinkOffer**](docs/Api/AmICitedLinkExchangeApi.md#evaluatelinkoffer) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/evaluate | Evaluate Link Offer
*AmICitedLinkExchangeApi* | [**getLinkPartner**](docs/Api/AmICitedLinkExchangeApi.md#getlinkpartner) | **GET** /v2/amicited/link-partners/{partner_id} | Get Link Partner
*AmICitedLinkExchangeApi* | [**getLinkPublicProfile**](docs/Api/AmICitedLinkExchangeApi.md#getlinkpublicprofile) | **GET** /v2/amicited/link-partners/public-profile | Get Link Public Profile
*AmICitedLinkExchangeApi* | [**getLinkTargetAnchorMix**](docs/Api/AmICitedLinkExchangeApi.md#getlinktargetanchormix) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/anchors | Get Link Target Anchor Mix
*AmICitedLinkExchangeApi* | [**getLinkTargetImpact**](docs/Api/AmICitedLinkExchangeApi.md#getlinktargetimpact) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/impact | Get Link Target Impact
*AmICitedLinkExchangeApi* | [**listLinkPartnerPriceCurrencies**](docs/Api/AmICitedLinkExchangeApi.md#listlinkpartnerpricecurrencies) | **GET** /v2/amicited/link-partners/currencies | List Link Partner Price Currencies
*AmICitedLinkExchangeApi* | [**listLinkPartners**](docs/Api/AmICitedLinkExchangeApi.md#listlinkpartners) | **GET** /v2/amicited/link-partners | List Link Partners
*AmICitedLinkExchangeApi* | [**listLinkTargets**](docs/Api/AmICitedLinkExchangeApi.md#listlinktargets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets | List Link Targets
*AmICitedLinkExchangeApi* | [**suggestLinkTargets**](docs/Api/AmICitedLinkExchangeApi.md#suggestlinktargets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/target-candidates | Suggest Link Targets
*AmICitedLinkExchangeApi* | [**updateLinkPartner**](docs/Api/AmICitedLinkExchangeApi.md#updatelinkpartner) | **PATCH** /v2/amicited/link-partners/{partner_id} | Update Link Partner
*AmICitedLinkExchangeApi* | [**updateLinkPublicProfile**](docs/Api/AmICitedLinkExchangeApi.md#updatelinkpublicprofile) | **PATCH** /v2/amicited/link-partners/public-profile | Update Link Public Profile
*AmICitedLinkExchangeApi* | [**updateLinkTarget**](docs/Api/AmICitedLinkExchangeApi.md#updatelinktarget) | **PATCH** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Update Link Target
*AmICitedLinkResearchApi* | [**addLinkProspect**](docs/Api/AmICitedLinkResearchApi.md#addlinkprospect) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects | Add Link Prospect
*AmICitedLinkResearchApi* | [**getAuthorityFlow**](docs/Api/AmICitedLinkResearchApi.md#getauthorityflow) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/authority-flow | Get Authority Flow
*AmICitedLinkResearchApi* | [**getBrokenPages**](docs/Api/AmICitedLinkResearchApi.md#getbrokenpages) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/broken-pages | Get Broken Pages
*AmICitedLinkResearchApi* | [**getCompetitorBacklinks**](docs/Api/AmICitedLinkResearchApi.md#getcompetitorbacklinks) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks/report | Get Competitor Backlinks
*AmICitedLinkResearchApi* | [**getCompetitorGap**](docs/Api/AmICitedLinkResearchApi.md#getcompetitorgap) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap | Get Competitor Gap
*AmICitedLinkResearchApi* | [**getCompetitorGapPages**](docs/Api/AmICitedLinkResearchApi.md#getcompetitorgappages) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap/pages | Get Competitor Gap Pages
*AmICitedLinkResearchApi* | [**getPartnerNetwork**](docs/Api/AmICitedLinkResearchApi.md#getpartnernetwork) | **GET** /v2/amicited/domains/{domain_id}/link-research/partner-network | Get Partner Network
*AmICitedLinkResearchApi* | [**listCitedProspects**](docs/Api/AmICitedLinkResearchApi.md#listcitedprospects) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/cited | List Cited Prospects
*AmICitedLinkResearchApi* | [**listCompetitorBacklinkLookups**](docs/Api/AmICitedLinkResearchApi.md#listcompetitorbacklinklookups) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks | List Competitor Backlink Lookups
*AmICitedLinkResearchApi* | [**listLostLinks**](docs/Api/AmICitedLinkResearchApi.md#listlostlinks) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/lost-links | List Lost Links
*AmICitedLinkResearchApi* | [**refreshBacklinkPages**](docs/Api/AmICitedLinkResearchApi.md#refreshbacklinkpages) | **POST** /v2/amicited/domains/{domain_id}/link-research/reclaim/broken-pages | Refresh Backlink Pages
*AmICitedLinkResearchApi* | [**runCompetitorBacklinks**](docs/Api/AmICitedLinkResearchApi.md#runcompetitorbacklinks) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks/report | Run Competitor Backlinks
*AmICitedLinkResearchApi* | [**runCompetitorGap**](docs/Api/AmICitedLinkResearchApi.md#runcompetitorgap) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap | Run Competitor Gap
*AmICitedLinkResearchApi* | [**runCompetitorGapPages**](docs/Api/AmICitedLinkResearchApi.md#runcompetitorgappages) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap/pages | Run Competitor Gap Pages
*AmICitedLinkResearchApi* | [**runPartnerNetwork**](docs/Api/AmICitedLinkResearchApi.md#runpartnernetwork) | **POST** /v2/amicited/domains/{domain_id}/link-research/partner-network | Run Partner Network
*AmICitedLinkedInApi* | [**getAudience**](docs/Api/AmICitedLinkedInApi.md#getaudience) | **GET** /v2/amicited/linkedin-platform/audience | Get Audience
*AmICitedLinkedInApi* | [**getBudgets**](docs/Api/AmICitedLinkedInApi.md#getbudgets) | **GET** /v2/amicited/linkedin-platform/budgets | Get Budgets
*AmICitedLinkedInApi* | [**getCampaignGroups**](docs/Api/AmICitedLinkedInApi.md#getcampaigngroups) | **GET** /v2/amicited/linkedin-platform/campaign-groups | Get Campaign Groups
*AmICitedLinkedInApi* | [**getCompanies**](docs/Api/AmICitedLinkedInApi.md#getcompanies) | **GET** /v2/amicited/linkedin-platform/companies | Get Companies
*AmICitedLinkedInApi* | [**getConversions**](docs/Api/AmICitedLinkedInApi.md#getconversions) | **GET** /v2/amicited/linkedin-platform/conversions | Get Conversions
*AmICitedLinkedInApi* | [**getCostTrends**](docs/Api/AmICitedLinkedInApi.md#getcosttrends) | **GET** /v2/amicited/linkedin-platform/cost-trends | Get Cost Trends
*AmICitedLinkedInApi* | [**getCreatives**](docs/Api/AmICitedLinkedInApi.md#getcreatives) | **GET** /v2/amicited/linkedin-platform/creatives | Get Creatives
*AmICitedLinkedInApi* | [**getFrequency**](docs/Api/AmICitedLinkedInApi.md#getfrequency) | **GET** /v2/amicited/linkedin-platform/frequency | Get Frequency
*AmICitedLinkedInApi* | [**getLinkedinCampaigns**](docs/Api/AmICitedLinkedInApi.md#getlinkedincampaigns) | **GET** /v2/amicited/linkedin-platform/campaigns | Get Linkedin Campaigns
*AmICitedLinkedInApi* | [**getLinkedinPerformance**](docs/Api/AmICitedLinkedInApi.md#getlinkedinperformance) | **GET** /v2/amicited/linkedin-platform/performance | Get Linkedin Performance
*AmICitedLinkedInApi* | [**getMovers**](docs/Api/AmICitedLinkedInApi.md#getmovers) | **GET** /v2/amicited/linkedin-platform/movers | Get Movers
*AmICitedLinkedInApi* | [**getPacing**](docs/Api/AmICitedLinkedInApi.md#getpacing) | **GET** /v2/amicited/linkedin-platform/pacing | Get Pacing
*AmICitedLinkedInApi* | [**getRestatement**](docs/Api/AmICitedLinkedInApi.md#getrestatement) | **GET** /v2/amicited/linkedin-platform/restatement | Get Restatement
*AmICitedLinkedInApi* | [**getWeekday**](docs/Api/AmICitedLinkedInApi.md#getweekday) | **GET** /v2/amicited/linkedin-platform/weekday | Get Weekday
*AmICitedLlmsTxtReviewApi* | [**getLlmsReviewComparison**](docs/Api/AmICitedLlmsTxtReviewApi.md#getllmsreviewcomparison) | **GET** /v2/amicited/domains/{domain_id}/llms-review/comparison | Get Llms Review Comparison
*AmICitedLlmsTxtReviewApi* | [**getLlmsReviewLatest**](docs/Api/AmICitedLlmsTxtReviewApi.md#getllmsreviewlatest) | **GET** /v2/amicited/domains/{domain_id}/llms-review/latest | Get Llms Review Latest
*AmICitedLlmsTxtReviewApi* | [**regenerateLlmsReview**](docs/Api/AmICitedLlmsTxtReviewApi.md#regeneratellmsreview) | **POST** /v2/amicited/domains/{domain_id}/llms-review/regenerate | Regenerate Llms Review
*AmICitedLlmsTxtReviewApi* | [**reprocessCompetitorLlmsReviews**](docs/Api/AmICitedLlmsTxtReviewApi.md#reprocesscompetitorllmsreviews) | **POST** /v2/amicited/domains/{domain_id}/llms-review/reprocess-competitors | Reprocess Competitor Llms Reviews
*AmICitedLocalResultsApi* | [**submitAmicitedLocalResults**](docs/Api/AmICitedLocalResultsApi.md#submitamicitedlocalresults) | **POST** /v2/amicited/local-results | Submit Amicited Local Results
*AmICitedMCPApi* | [**getAmicitedMcpConnection**](docs/Api/AmICitedMCPApi.md#getamicitedmcpconnection) | **GET** /v2/amicited/mcp | Get Amicited Mcp Connection
*AmICitedMCPApi* | [**listAmicitedMcpConnections**](docs/Api/AmICitedMCPApi.md#listamicitedmcpconnections) | **GET** /v2/amicited/mcp/connections | List Amicited Mcp Connections
*AmICitedMCPApi* | [**revokeAmicitedMcpConnection**](docs/Api/AmICitedMCPApi.md#revokeamicitedmcpconnection) | **DELETE** /v2/amicited/mcp/connections/{connection_id} | Revoke Amicited Mcp Connection
*AmICitedMarketingMixApi* | [**cancelJob**](docs/Api/AmICitedMarketingMixApi.md#canceljob) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs/{job_id}/cancel | Cancel Job
*AmICitedMarketingMixApi* | [**createModel**](docs/Api/AmICitedMarketingMixApi.md#createmodel) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models | Create Model
*AmICitedMarketingMixApi* | [**deleteModel**](docs/Api/AmICitedMarketingMixApi.md#deletemodel) | **DELETE** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Delete Model
*AmICitedMarketingMixApi* | [**deleteVersion**](docs/Api/AmICitedMarketingMixApi.md#deleteversion) | **DELETE** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions/{version_id} | Delete Version
*AmICitedMarketingMixApi* | [**getCampaignGroupSuggestion**](docs/Api/AmICitedMarketingMixApi.md#getcampaigngroupsuggestion) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/campaign-group-suggestions/{task_id} | Get Campaign Group Suggestion
*AmICitedMarketingMixApi* | [**getJob**](docs/Api/AmICitedMarketingMixApi.md#getjob) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs/{job_id} | Get Job
*AmICitedMarketingMixApi* | [**getModel**](docs/Api/AmICitedMarketingMixApi.md#getmodel) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Get Model
*AmICitedMarketingMixApi* | [**getStatus**](docs/Api/AmICitedMarketingMixApi.md#getstatus) | **GET** /v2/amicited/marketing-mix | Get Status
*AmICitedMarketingMixApi* | [**getVersion**](docs/Api/AmICitedMarketingMixApi.md#getversion) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions/{version_id} | Get Version
*AmICitedMarketingMixApi* | [**listCampaigns**](docs/Api/AmICitedMarketingMixApi.md#listcampaigns) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/campaigns | List Campaigns
*AmICitedMarketingMixApi* | [**listGa4Events**](docs/Api/AmICitedMarketingMixApi.md#listga4events) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/ga4-events | List Ga4 Events
*AmICitedMarketingMixApi* | [**listJobs**](docs/Api/AmICitedMarketingMixApi.md#listjobs) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs | List Jobs
*AmICitedMarketingMixApi* | [**listModels**](docs/Api/AmICitedMarketingMixApi.md#listmodels) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models | List Models
*AmICitedMarketingMixApi* | [**listScenarios**](docs/Api/AmICitedMarketingMixApi.md#listscenarios) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/scenarios | List Scenarios
*AmICitedMarketingMixApi* | [**listVersions**](docs/Api/AmICitedMarketingMixApi.md#listversions) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions | List Versions
*AmICitedMarketingMixApi* | [**readiness**](docs/Api/AmICitedMarketingMixApi.md#readiness) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/readiness | Readiness
*AmICitedMarketingMixApi* | [**scenario**](docs/Api/AmICitedMarketingMixApi.md#scenario) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/scenarios | Scenario
*AmICitedMarketingMixApi* | [**sourceMetadata**](docs/Api/AmICitedMarketingMixApi.md#sourcemetadata) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/source-metadata | Source Metadata
*AmICitedMarketingMixApi* | [**startCampaignGroupSuggestion**](docs/Api/AmICitedMarketingMixApi.md#startcampaigngroupsuggestion) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/campaign-group-suggestions | Start Campaign Group Suggestion
*AmICitedMarketingMixApi* | [**train**](docs/Api/AmICitedMarketingMixApi.md#train) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/train | Train
*AmICitedMarketingMixApi* | [**updateModel**](docs/Api/AmICitedMarketingMixApi.md#updatemodel) | **PATCH** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Update Model
*AmICitedMetaApi* | [**getAdsetEfficiency**](docs/Api/AmICitedMetaApi.md#getadsetefficiency) | **GET** /v2/amicited/meta-platform/audience-efficiency | Get Adset Efficiency
*AmICitedMetaApi* | [**getAttributionReality**](docs/Api/AmICitedMetaApi.md#getattributionreality) | **GET** /v2/amicited/meta-platform/attribution-reality | Get Attribution Reality
*AmICitedMetaApi* | [**getDayparting**](docs/Api/AmICitedMetaApi.md#getdayparting) | **GET** /v2/amicited/meta-platform/dayparting | Get Dayparting
*AmICitedMetaApi* | [**getMetaCampaigns**](docs/Api/AmICitedMetaApi.md#getmetacampaigns) | **GET** /v2/amicited/meta-platform/campaigns | Get Meta Campaigns
*AmICitedMetaApi* | [**getMetaPerformance**](docs/Api/AmICitedMetaApi.md#getmetaperformance) | **GET** /v2/amicited/meta-platform/performance | Get Meta Performance
*AmICitedMetaApi* | [**getMetaScaling**](docs/Api/AmICitedMetaApi.md#getmetascaling) | **GET** /v2/amicited/meta-platform/scaling | Get Meta Scaling
*AmICitedMetaApi* | [**getNewCustomerCac**](docs/Api/AmICitedMetaApi.md#getnewcustomercac) | **GET** /v2/amicited/meta-platform/new-customer-cac | Get New Customer Cac
*AmICitedMetaApi* | [**getProfitTrueRoas**](docs/Api/AmICitedMetaApi.md#getprofittrueroas) | **GET** /v2/amicited/meta-platform/profit-true-roas | Get Profit True Roas
*AmICitedMetaApi* | [**getSaturation**](docs/Api/AmICitedMetaApi.md#getsaturation) | **GET** /v2/amicited/meta-platform/saturation | Get Saturation
*AmICitedPlatformConnectionsApi* | [**confirmImport**](docs/Api/AmICitedPlatformConnectionsApi.md#confirmimport) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import | Confirm Import
*AmICitedPlatformConnectionsApi* | [**createImportQuote**](docs/Api/AmICitedPlatformConnectionsApi.md#createimportquote) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-quote | Create Import Quote
*AmICitedPlatformConnectionsApi* | [**deleteDomainPlatformConnection**](docs/Api/AmICitedPlatformConnectionsApi.md#deletedomainplatformconnection) | **DELETE** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Delete Domain Platform Connection
*AmICitedPlatformConnectionsApi* | [**getDomainPlatformConnection**](docs/Api/AmICitedPlatformConnectionsApi.md#getdomainplatformconnection) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Get Domain Platform Connection
*AmICitedPlatformConnectionsApi* | [**listAvailablePlatformResources**](docs/Api/AmICitedPlatformConnectionsApi.md#listavailableplatformresources) | **GET** /v2/amicited/platform-connections/resources/{platform} | List Available Platform Resources
*AmICitedPlatformConnectionsApi* | [**listDomainPlatformConnections**](docs/Api/AmICitedPlatformConnectionsApi.md#listdomainplatformconnections) | **GET** /v2/amicited/platform-connections/domains/{domain_id} | List Domain Platform Connections
*AmICitedPlatformConnectionsApi* | [**listImportOptions**](docs/Api/AmICitedPlatformConnectionsApi.md#listimportoptions) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-options | List Import Options
*AmICitedPlatformConnectionsApi* | [**listMetaCampaigns**](docs/Api/AmICitedPlatformConnectionsApi.md#listmetacampaigns) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns | List Meta Campaigns
*AmICitedPlatformConnectionsApi* | [**listPlatformSyncStatuses**](docs/Api/AmICitedPlatformConnectionsApi.md#listplatformsyncstatuses) | **GET** /v2/amicited/platform-connections/sync-status | List Platform Sync Statuses
*AmICitedPlatformConnectionsApi* | [**previewMetaCampaigns**](docs/Api/AmICitedPlatformConnectionsApi.md#previewmetacampaigns) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns/preview | Preview Meta Campaigns
*AmICitedPlatformConnectionsApi* | [**reimportHistory**](docs/Api/AmICitedPlatformConnectionsApi.md#reimporthistory) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/reimport-history | Reimport History
*AmICitedPlatformConnectionsApi* | [**retryImport**](docs/Api/AmICitedPlatformConnectionsApi.md#retryimport) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/retry-import | Retry Import
*AmICitedPlatformConnectionsApi* | [**setMetaCampaignScope**](docs/Api/AmICitedPlatformConnectionsApi.md#setmetacampaignscope) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaign-scope | Set Meta Campaign Scope
*AmICitedPlatformConnectionsApi* | [**upsertDomainPlatformConnection**](docs/Api/AmICitedPlatformConnectionsApi.md#upsertdomainplatformconnection) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Upsert Domain Platform Connection
*AmICitedPlatformReportsApi* | [**getPlatformReportPreviews**](docs/Api/AmICitedPlatformReportsApi.md#getplatformreportpreviews) | **GET** /v2/amicited/platform-report-previews | Get Platform Report Previews
*AmICitedPromptSuggestionsApi* | [**deleteAmicitedPromptSuggestion**](docs/Api/AmICitedPromptSuggestionsApi.md#deleteamicitedpromptsuggestion) | **DELETE** /v2/amicited/domains/{domain_id}/prompt-suggestions/{suggestion_id} | Delete Amicited Prompt Suggestion
*AmICitedPromptSuggestionsApi* | [**listAmicitedPromptSuggestions**](docs/Api/AmICitedPromptSuggestionsApi.md#listamicitedpromptsuggestions) | **GET** /v2/amicited/prompt-suggestions | List Amicited Prompt Suggestions
*AmICitedPromptSuggestionsApi* | [**recordAmicitedPromptSuggestion**](docs/Api/AmICitedPromptSuggestionsApi.md#recordamicitedpromptsuggestion) | **POST** /v2/amicited/prompt-suggestions/record | Record Amicited Prompt Suggestion
*AmICitedPromptsApi* | [**analyzeAmicitedPromptCoverageOwner**](docs/Api/AmICitedPromptsApi.md#analyzeamicitedpromptcoverageowner) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/analyze-owner | Analyze Amicited Prompt Coverage Owner
*AmICitedPromptsApi* | [**clearAmicitedPromptCoverageOwner**](docs/Api/AmICitedPromptsApi.md#clearamicitedpromptcoverageowner) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Clear Amicited Prompt Coverage Owner
*AmICitedPromptsApi* | [**createAmicitedPrompt**](docs/Api/AmICitedPromptsApi.md#createamicitedprompt) | **POST** /v2/amicited/prompts/ | Create Amicited Prompt
*AmICitedPromptsApi* | [**createAmicitedPromptsBulk**](docs/Api/AmICitedPromptsApi.md#createamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk | Create Amicited Prompts Bulk
*AmICitedPromptsApi* | [**deleteAmicitedPrompt**](docs/Api/AmICitedPromptsApi.md#deleteamicitedprompt) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Delete Amicited Prompt
*AmICitedPromptsApi* | [**deleteAmicitedPromptsBulk**](docs/Api/AmICitedPromptsApi.md#deleteamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk-delete | Delete Amicited Prompts Bulk
*AmICitedPromptsApi* | [**exportAmicitedPrompt**](docs/Api/AmICitedPromptsApi.md#exportamicitedprompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/export | Export Amicited Prompt
*AmICitedPromptsApi* | [**generateAmicitedPromptFanout**](docs/Api/AmICitedPromptsApi.md#generateamicitedpromptfanout) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/generate | Generate Amicited Prompt Fanout
*AmICitedPromptsApi* | [**generateAmicitedPromptsFromUrl**](docs/Api/AmICitedPromptsApi.md#generateamicitedpromptsfromurl) | **POST** /v2/amicited/prompts/generate-from-url | Generate Amicited Prompts From Url
*AmICitedPromptsApi* | [**getAmicitedPrompt**](docs/Api/AmICitedPromptsApi.md#getamicitedprompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Get Amicited Prompt
*AmICitedPromptsApi* | [**getAmicitedPromptCoverage**](docs/Api/AmICitedPromptsApi.md#getamicitedpromptcoverage) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage | Get Amicited Prompt Coverage
*AmICitedPromptsApi* | [**getAmicitedPromptFanout**](docs/Api/AmICitedPromptsApi.md#getamicitedpromptfanout) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out | Get Amicited Prompt Fanout
*AmICitedPromptsApi* | [**getAmicitedPromptFanoutHistory**](docs/Api/AmICitedPromptsApi.md#getamicitedpromptfanouthistory) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/history | Get Amicited Prompt Fanout History
*AmICitedPromptsApi* | [**getAmicitedPromptMonitoringForecast**](docs/Api/AmICitedPromptsApi.md#getamicitedpromptmonitoringforecast) | **GET** /v2/amicited/prompts/monitoring/forecast | Get Amicited Prompt Monitoring Forecast
*AmICitedPromptsApi* | [**getAmicitedPromptsCsvExportStatus**](docs/Api/AmICitedPromptsApi.md#getamicitedpromptscsvexportstatus) | **GET** /v2/amicited/prompts/export-csv/{task_id} | Get Amicited Prompts Csv Export Status
*AmICitedPromptsApi* | [**listAmicitedPromptArticles**](docs/Api/AmICitedPromptsApi.md#listamicitedpromptarticles) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/articles | List Amicited Prompt Articles
*AmICitedPromptsApi* | [**listAmicitedPromptFanoutSuggestions**](docs/Api/AmICitedPromptsApi.md#listamicitedpromptfanoutsuggestions) | **GET** /v2/amicited/domains/{domain_id}/prompts/fan-out-suggestions | List Amicited Prompt Fanout Suggestions
*AmICitedPromptsApi* | [**listAmicitedPrompts**](docs/Api/AmICitedPromptsApi.md#listamicitedprompts) | **GET** /v2/amicited/prompts/ | List Amicited Prompts
*AmICitedPromptsApi* | [**listAmicitedProviders**](docs/Api/AmICitedPromptsApi.md#listamicitedproviders) | **GET** /v2/amicited/prompts/providers | List Amicited Providers
*AmICitedPromptsApi* | [**lookupAmicitedPrompts**](docs/Api/AmICitedPromptsApi.md#lookupamicitedprompts) | **POST** /v2/amicited/prompts/bulk-lookup | Lookup Amicited Prompts
*AmICitedPromptsApi* | [**previewAmicitedPromptMonitoringChange**](docs/Api/AmICitedPromptsApi.md#previewamicitedpromptmonitoringchange) | **POST** /v2/amicited/prompts/monitoring/forecast | Preview Amicited Prompt Monitoring Change
*AmICitedPromptsApi* | [**recomputeAmicitedPromptCoverage**](docs/Api/AmICitedPromptsApi.md#recomputeamicitedpromptcoverage) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/recompute | Recompute Amicited Prompt Coverage
*AmICitedPromptsApi* | [**reprocessAmicitedPrompt**](docs/Api/AmICitedPromptsApi.md#reprocessamicitedprompt) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/reprocess | Reprocess Amicited Prompt
*AmICitedPromptsApi* | [**reprocessAmicitedPromptsBulk**](docs/Api/AmICitedPromptsApi.md#reprocessamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk-reprocess | Reprocess Amicited Prompts Bulk
*AmICitedPromptsApi* | [**setAmicitedPromptCoverageOwner**](docs/Api/AmICitedPromptsApi.md#setamicitedpromptcoverageowner) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Set Amicited Prompt Coverage Owner
*AmICitedPromptsApi* | [**setAmicitedPromptsCountryBulk**](docs/Api/AmICitedPromptsApi.md#setamicitedpromptscountrybulk) | **POST** /v2/amicited/prompts/bulk-country | Set Amicited Prompts Country Bulk
*AmICitedPromptsApi* | [**setAmicitedPromptsProvidersBulk**](docs/Api/AmICitedPromptsApi.md#setamicitedpromptsprovidersbulk) | **POST** /v2/amicited/prompts/bulk-providers | Set Amicited Prompts Providers Bulk
*AmICitedPromptsApi* | [**setAmicitedPromptsScheduleBulk**](docs/Api/AmICitedPromptsApi.md#setamicitedpromptsschedulebulk) | **POST** /v2/amicited/prompts/bulk-schedule | Set Amicited Prompts Schedule Bulk
*AmICitedPromptsApi* | [**setAmicitedPromptsTagBulk**](docs/Api/AmICitedPromptsApi.md#setamicitedpromptstagbulk) | **POST** /v2/amicited/prompts/bulk-tag | Set Amicited Prompts Tag Bulk
*AmICitedPromptsApi* | [**startAmicitedPromptsCsvExport**](docs/Api/AmICitedPromptsApi.md#startamicitedpromptscsvexport) | **POST** /v2/amicited/prompts/export-csv | Start Amicited Prompts Csv Export
*AmICitedPromptsApi* | [**updateAmicitedPrompt**](docs/Api/AmICitedPromptsApi.md#updateamicitedprompt) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Update Amicited Prompt
*AmICitedPublicArticlesApi* | [**getAmicitedPublicArticle**](docs/Api/AmICitedPublicArticlesApi.md#getamicitedpublicarticle) | **GET** /v2/amicited/public-articles/{public_share_id} | Get Amicited Public Article
*AmICitedPublicStatusApi* | [**confirmStatusPageSubscription**](docs/Api/AmICitedPublicStatusApi.md#confirmstatuspagesubscription) | **GET** /v2/public/amicited/status/confirm/{confirm_token} | Confirm Status Page Subscription
*AmICitedPublicStatusApi* | [**getPublicStatusPage**](docs/Api/AmICitedPublicStatusApi.md#getpublicstatuspage) | **GET** /v2/public/amicited/status/{slug} | Get Public Status Page
*AmICitedPublicStatusApi* | [**subscribePublicStatusPage**](docs/Api/AmICitedPublicStatusApi.md#subscribepublicstatuspage) | **POST** /v2/public/amicited/status/{slug}/subscribe | Subscribe Public Status Page
*AmICitedPublicStatusApi* | [**unsubscribeStatusPageConfirm**](docs/Api/AmICitedPublicStatusApi.md#unsubscribestatuspageconfirm) | **GET** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Confirm
*AmICitedPublicStatusApi* | [**unsubscribeStatusPageSubscription**](docs/Api/AmICitedPublicStatusApi.md#unsubscribestatuspagesubscription) | **POST** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Subscription
*AmICitedRankingsApi* | [**getRankingsMeta**](docs/Api/AmICitedRankingsApi.md#getrankingsmeta) | **GET** /v2/public/amicited/rankings/meta | Get Rankings Meta
*AmICitedRankingsApi* | [**getRankingsReport**](docs/Api/AmICitedRankingsApi.md#getrankingsreport) | **GET** /v2/public/amicited/rankings/{week}/{report}/{engine}/{category}/{intent}/{period} | Get Rankings Report
*AmICitedReportSchedulesApi* | [**createReportSchedule**](docs/Api/AmICitedReportSchedulesApi.md#createreportschedule) | **POST** /v2/amicited/report-schedules | Create Report Schedule
*AmICitedReportSchedulesApi* | [**deleteReportSchedule**](docs/Api/AmICitedReportSchedulesApi.md#deletereportschedule) | **DELETE** /v2/amicited/report-schedules/{schedule_id} | Delete Report Schedule
*AmICitedReportSchedulesApi* | [**leaveReportSchedule**](docs/Api/AmICitedReportSchedulesApi.md#leavereportschedule) | **DELETE** /v2/amicited/report-schedules/{schedule_id}/recipients/me | Leave Report Schedule
*AmICitedReportSchedulesApi* | [**listReceivedReportSchedules**](docs/Api/AmICitedReportSchedulesApi.md#listreceivedreportschedules) | **GET** /v2/amicited/report-schedules/received | List Received Report Schedules
*AmICitedReportSchedulesApi* | [**listReportSchedules**](docs/Api/AmICitedReportSchedulesApi.md#listreportschedules) | **GET** /v2/amicited/report-schedules | List Report Schedules
*AmICitedReportSchedulesApi* | [**sendReportScheduleNow**](docs/Api/AmICitedReportSchedulesApi.md#sendreportschedulenow) | **POST** /v2/amicited/report-schedules/{schedule_id}/send | Send Report Schedule Now
*AmICitedReportSchedulesApi* | [**updateReportSchedule**](docs/Api/AmICitedReportSchedulesApi.md#updatereportschedule) | **PATCH** /v2/amicited/report-schedules/{schedule_id} | Update Report Schedule
*AmICitedReportsApi* | [**getAuthority**](docs/Api/AmICitedReportsApi.md#getauthority) | **GET** /v2/amicited/reports/authority | Get Authority
*AmICitedReportsApi* | [**getAuthorityCorrelation**](docs/Api/AmICitedReportsApi.md#getauthoritycorrelation) | **GET** /v2/amicited/reports/authority-correlation | Get Authority Correlation
*AmICitedReportsApi* | [**getAuthorityPositions**](docs/Api/AmICitedReportsApi.md#getauthoritypositions) | **GET** /v2/amicited/reports/authority-correlation/positions | Get Authority Positions
*AmICitedReportsApi* | [**getCannibalizationQueries**](docs/Api/AmICitedReportsApi.md#getcannibalizationqueries) | **GET** /v2/amicited/reports/cannibalization/queries | Get Cannibalization Queries
*AmICitedReportsApi* | [**getCannibalizationQuery**](docs/Api/AmICitedReportsApi.md#getcannibalizationquery) | **GET** /v2/amicited/reports/cannibalization/query | Get Cannibalization Query
*AmICitedReportsApi* | [**getCannibalizationTrend**](docs/Api/AmICitedReportsApi.md#getcannibalizationtrend) | **GET** /v2/amicited/reports/cannibalization/trend | Get Cannibalization Trend
*AmICitedReportsApi* | [**getCompetitorSitemapStructure**](docs/Api/AmICitedReportsApi.md#getcompetitorsitemapstructure) | **GET** /v2/amicited/reports/competitor-sitemaps/structure | Get Competitor Sitemap Structure
*AmICitedReportsApi* | [**getCompetitorSitemapVelocity**](docs/Api/AmICitedReportsApi.md#getcompetitorsitemapvelocity) | **GET** /v2/amicited/reports/competitor-sitemaps/velocity | Get Competitor Sitemap Velocity
*AmICitedReportsApi* | [**getCompetitorSitemapVocabulary**](docs/Api/AmICitedReportsApi.md#getcompetitorsitemapvocabulary) | **GET** /v2/amicited/reports/competitor-sitemaps/vocabulary | Get Competitor Sitemap Vocabulary
*AmICitedReportsApi* | [**getContentChangeKeywords**](docs/Api/AmICitedReportsApi.md#getcontentchangekeywords) | **GET** /v2/amicited/reports/content-changes/keywords | Get Content Change Keywords
*AmICitedReportsApi* | [**getContentChanges**](docs/Api/AmICitedReportsApi.md#getcontentchanges) | **GET** /v2/amicited/reports/content-changes | Get Content Changes
*AmICitedReportsApi* | [**getContentKeywordPagePairs**](docs/Api/AmICitedReportsApi.md#getcontentkeywordpagepairs) | **GET** /v2/amicited/reports/content-keyword-page-pairs | Get Content Keyword Page Pairs
*AmICitedReportsApi* | [**getCtrGap**](docs/Api/AmICitedReportsApi.md#getctrgap) | **GET** /v2/amicited/reports/ctr-gap | Get Ctr Gap
*AmICitedReportsApi* | [**getIndexBloat**](docs/Api/AmICitedReportsApi.md#getindexbloat) | **GET** /v2/amicited/reports/index-bloat | Get Index Bloat
*AmICitedReportsApi* | [**getIndexBloatZeroImpressionsTimeline**](docs/Api/AmICitedReportsApi.md#getindexbloatzeroimpressionstimeline) | **GET** /v2/amicited/reports/index-bloat/zero-impressions-timeline | Get Index Bloat Zero Impressions Timeline
*AmICitedReportsApi* | [**getIntentSeries**](docs/Api/AmICitedReportsApi.md#getintentseries) | **GET** /v2/amicited/reports/intent-series | Get Intent Series
*AmICitedReportsApi* | [**getInverseGap**](docs/Api/AmICitedReportsApi.md#getinversegap) | **GET** /v2/amicited/reports/citation-gap/inverse | Get Inverse Gap
*AmICitedReportsApi* | [**getInverseGapPrompts**](docs/Api/AmICitedReportsApi.md#getinversegapprompts) | **GET** /v2/amicited/reports/citation-gap/inverse/prompts | Get Inverse Gap Prompts
*AmICitedReportsApi* | [**getInvisibleWinners**](docs/Api/AmICitedReportsApi.md#getinvisiblewinners) | **GET** /v2/amicited/reports/citation-gap/invisible-winners | Get Invisible Winners
*AmICitedReportsApi* | [**getKeywordPagePairs**](docs/Api/AmICitedReportsApi.md#getkeywordpagepairs) | **GET** /v2/amicited/reports/keyword-page-pairs | Get Keyword Page Pairs
*AmICitedReportsApi* | [**getNgrams**](docs/Api/AmICitedReportsApi.md#getngrams) | **GET** /v2/amicited/reports/ngrams | Get Ngrams
*AmICitedReportsApi* | [**getOpportunitiesOverview**](docs/Api/AmICitedReportsApi.md#getopportunitiesoverview) | **GET** /v2/amicited/reports/opportunities-overview | Get Opportunities Overview
*AmICitedReportsApi* | [**getPageFamilyHealth**](docs/Api/AmICitedReportsApi.md#getpagefamilyhealth) | **GET** /v2/amicited/reports/page-families/health | Get Page Family Health
*AmICitedReportsApi* | [**getPageFamilyMarketRollup**](docs/Api/AmICitedReportsApi.md#getpagefamilymarketrollup) | **GET** /v2/amicited/reports/page-families/market-rollup | Get Page Family Market Rollup
*AmICitedReportsApi* | [**getPageFamilyRelationTimeline**](docs/Api/AmICitedReportsApi.md#getpagefamilyrelationtimeline) | **GET** /v2/amicited/reports/page-families/timeline | Get Page Family Relation Timeline
*AmICitedReportsApi* | [**getPageFamilyTraffic**](docs/Api/AmICitedReportsApi.md#getpagefamilytraffic) | **GET** /v2/amicited/reports/page-families/traffic | Get Page Family Traffic
*AmICitedReportsApi* | [**getPageFamilyTranslationGaps**](docs/Api/AmICitedReportsApi.md#getpagefamilytranslationgaps) | **GET** /v2/amicited/reports/page-families/translation-gaps | Get Page Family Translation Gaps
*AmICitedReportsApi* | [**getPaidGaps**](docs/Api/AmICitedReportsApi.md#getpaidgaps) | **GET** /v2/amicited/reports/paid-gaps | Get Paid Gaps
*AmICitedReportsApi* | [**getPaidKeywordPagePairs**](docs/Api/AmICitedReportsApi.md#getpaidkeywordpagepairs) | **GET** /v2/amicited/reports/paid-keyword-page-pairs | Get Paid Keyword Page Pairs
*AmICitedReportsApi* | [**getPositionMoverCauses**](docs/Api/AmICitedReportsApi.md#getpositionmovercauses) | **GET** /v2/amicited/reports/position-movers/causes | Get Position Mover Causes
*AmICitedReportsApi* | [**getPositionMoverCounts**](docs/Api/AmICitedReportsApi.md#getpositionmovercounts) | **GET** /v2/amicited/reports/position-movers/counts | Get Position Mover Counts
*AmICitedReportsApi* | [**getPositionMoverCrossing**](docs/Api/AmICitedReportsApi.md#getpositionmovercrossing) | **GET** /v2/amicited/reports/position-movers/segments/crossing | Get Position Mover Crossing
*AmICitedReportsApi* | [**getPositionMoverDailyCounts**](docs/Api/AmICitedReportsApi.md#getpositionmoverdailycounts) | **GET** /v2/amicited/reports/position-movers/daily-counts | Get Position Mover Daily Counts
*AmICitedReportsApi* | [**getPositionMoverSegments**](docs/Api/AmICitedReportsApi.md#getpositionmoversegments) | **GET** /v2/amicited/reports/position-movers/segments | Get Position Mover Segments
*AmICitedReportsApi* | [**getPositionMovers**](docs/Api/AmICitedReportsApi.md#getpositionmovers) | **GET** /v2/amicited/reports/position-movers | Get Position Movers
*AmICitedReportsApi* | [**getQuadrant**](docs/Api/AmICitedReportsApi.md#getquadrant) | **GET** /v2/amicited/reports/quadrant | Get Quadrant
*AmICitedReportsApi* | [**getQueryCoverage**](docs/Api/AmICitedReportsApi.md#getquerycoverage) | **GET** /v2/amicited/reports/query-coverage | Get Query Coverage
*AmICitedReportsApi* | [**getQueryCoverageSummary**](docs/Api/AmICitedReportsApi.md#getquerycoveragesummary) | **GET** /v2/amicited/reports/query-coverage/summary | Get Query Coverage Summary
*AmICitedReportsApi* | [**getShareOfSearch**](docs/Api/AmICitedReportsApi.md#getshareofsearch) | **GET** /v2/amicited/reports/share-of-search | Get Share Of Search
*AmICitedReportsApi* | [**getSiteOperators**](docs/Api/AmICitedReportsApi.md#getsiteoperators) | **GET** /v2/amicited/reports/site-operators | Get Site Operators
*AmICitedReportsApi* | [**getStrikingDistance**](docs/Api/AmICitedReportsApi.md#getstrikingdistance) | **GET** /v2/amicited/reports/striking-distance | Get Striking Distance
*AmICitedReportsApi* | [**getTrafficSeries**](docs/Api/AmICitedReportsApi.md#gettrafficseries) | **GET** /v2/amicited/reports/traffic-series | Get Traffic Series
*AmICitedReportsApi* | [**getTrafficSources**](docs/Api/AmICitedReportsApi.md#gettrafficsources) | **GET** /v2/amicited/reports/traffic-sources | Get Traffic Sources
*AmICitedReportsApi* | [**getUnifiedPages**](docs/Api/AmICitedReportsApi.md#getunifiedpages) | **GET** /v2/amicited/reports/pages | Get Unified Pages
*AmICitedScheduledPromptsApi* | [**createScheduledPrompt**](docs/Api/AmICitedScheduledPromptsApi.md#createscheduledprompt) | **POST** /v2/amicited/scheduled-prompts | Create Scheduled Prompt
*AmICitedScheduledPromptsApi* | [**deleteScheduledPrompt**](docs/Api/AmICitedScheduledPromptsApi.md#deletescheduledprompt) | **DELETE** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Delete Scheduled Prompt
*AmICitedScheduledPromptsApi* | [**getScheduledPrompt**](docs/Api/AmICitedScheduledPromptsApi.md#getscheduledprompt) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Get Scheduled Prompt
*AmICitedScheduledPromptsApi* | [**getScheduledPromptCalendar**](docs/Api/AmICitedScheduledPromptsApi.md#getscheduledpromptcalendar) | **GET** /v2/amicited/scheduled-prompts/calendar | Get Scheduled Prompt Calendar
*AmICitedScheduledPromptsApi* | [**listScheduledPromptRuns**](docs/Api/AmICitedScheduledPromptsApi.md#listscheduledpromptruns) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/runs | List Scheduled Prompt Runs
*AmICitedScheduledPromptsApi* | [**listScheduledPrompts**](docs/Api/AmICitedScheduledPromptsApi.md#listscheduledprompts) | **GET** /v2/amicited/scheduled-prompts | List Scheduled Prompts
*AmICitedScheduledPromptsApi* | [**runScheduledPromptNow**](docs/Api/AmICitedScheduledPromptsApi.md#runscheduledpromptnow) | **POST** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/run | Run Scheduled Prompt Now
*AmICitedScheduledPromptsApi* | [**updateScheduledPrompt**](docs/Api/AmICitedScheduledPromptsApi.md#updatescheduledprompt) | **PATCH** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Update Scheduled Prompt
*AmICitedSentimentApi* | [**getSentiment**](docs/Api/AmICitedSentimentApi.md#getsentiment) | **GET** /v2/amicited/analytics/sentiment | Get Sentiment
*AmICitedSentimentApi* | [**getSentimentAnswer**](docs/Api/AmICitedSentimentApi.md#getsentimentanswer) | **GET** /v2/amicited/analytics/sentiment/answer | Get Sentiment Answer
*AmICitedSentimentApi* | [**getSentimentMentions**](docs/Api/AmICitedSentimentApi.md#getsentimentmentions) | **GET** /v2/amicited/analytics/sentiment/mentions | Get Sentiment Mentions
*AmICitedSiteAuditApi* | [**confirmSiteAudit**](docs/Api/AmICitedSiteAuditApi.md#confirmsiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs | Confirm Site Audit
*AmICitedSiteAuditApi* | [**createLighthouseReport**](docs/Api/AmICitedSiteAuditApi.md#createlighthousereport) | **POST** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | Create Lighthouse Report
*AmICitedSiteAuditApi* | [**createSiteAuditSitemapDiscovery**](docs/Api/AmICitedSiteAuditApi.md#createsiteauditsitemapdiscovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries | Create Site Audit Sitemap Discovery
*AmICitedSiteAuditApi* | [**exportSiteAuditRuleLinks**](docs/Api/AmICitedSiteAuditApi.md#exportsiteauditrulelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links/export | Export Site Audit Rule Links
*AmICitedSiteAuditApi* | [**exportSiteAuditSignalPages**](docs/Api/AmICitedSiteAuditApi.md#exportsiteauditsignalpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages/export | Export Site Audit Signal Pages
*AmICitedSiteAuditApi* | [**getLighthouseReport**](docs/Api/AmICitedSiteAuditApi.md#getlighthousereport) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports/{report_id} | Get Lighthouse Report
*AmICitedSiteAuditApi* | [**getSiteAuditAnchorAlignment**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditanchoralignment) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-alignment | Get Site Audit Anchor Alignment
*AmICitedSiteAuditApi* | [**getSiteAuditAnchorTexts**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditanchortexts) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-texts | Get Site Audit Anchor Texts
*AmICitedSiteAuditApi* | [**getSiteAuditInternalLinks**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditinternallinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/internal-links | Get Site Audit Internal Links
*AmICitedSiteAuditApi* | [**getSiteAuditLiveResults**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditliveresults) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/live | Get Site Audit Live Results
*AmICitedSiteAuditApi* | [**getSiteAuditOverview**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditoverview) | **GET** /v2/amicited/domains/{domain_id}/site-audit/overview | Get Site Audit Overview
*AmICitedSiteAuditApi* | [**getSiteAuditResponseTimes**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditresponsetimes) | **GET** /v2/amicited/domains/{domain_id}/site-audit/response-times | Get Site Audit Response Times
*AmICitedSiteAuditApi* | [**getSiteAuditRuleLinkDrift**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditrulelinkdrift) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-link-drift | Get Site Audit Rule Link Drift
*AmICitedSiteAuditApi* | [**getSiteAuditRun**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditrun) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id} | Get Site Audit Run
*AmICitedSiteAuditApi* | [**getSiteAuditSignalCorrelations**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditsignalcorrelations) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-correlations | Get Site Audit Signal Correlations
*AmICitedSiteAuditApi* | [**getSiteAuditSignalPages**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditsignalpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages | Get Site Audit Signal Pages
*AmICitedSiteAuditApi* | [**getSiteAuditSitemapDiscovery**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditsitemapdiscovery) | **GET** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id} | Get Site Audit Sitemap Discovery
*AmICitedSiteAuditApi* | [**getSiteAuditVocabulary**](docs/Api/AmICitedSiteAuditApi.md#getsiteauditvocabulary) | **GET** /v2/amicited/domains/{domain_id}/site-audit/vocabulary | Get Site Audit Vocabulary
*AmICitedSiteAuditApi* | [**listLighthouseReports**](docs/Api/AmICitedSiteAuditApi.md#listlighthousereports) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | List Lighthouse Reports
*AmICitedSiteAuditApi* | [**listSiteAuditIssues**](docs/Api/AmICitedSiteAuditApi.md#listsiteauditissues) | **GET** /v2/amicited/domains/{domain_id}/site-audit/issues | List Site Audit Issues
*AmICitedSiteAuditApi* | [**listSiteAuditOutboundDomains**](docs/Api/AmICitedSiteAuditApi.md#listsiteauditoutbounddomains) | **GET** /v2/amicited/domains/{domain_id}/site-audit/outbound-domains | List Site Audit Outbound Domains
*AmICitedSiteAuditApi* | [**listSiteAuditPageLinks**](docs/Api/AmICitedSiteAuditApi.md#listsiteauditpagelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/links | List Site Audit Page Links
*AmICitedSiteAuditApi* | [**listSiteAuditPages**](docs/Api/AmICitedSiteAuditApi.md#listsiteauditpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/pages | List Site Audit Pages
*AmICitedSiteAuditApi* | [**listSiteAuditRuleLinks**](docs/Api/AmICitedSiteAuditApi.md#listsiteauditrulelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links | List Site Audit Rule Links
*AmICitedSiteAuditApi* | [**listSiteAuditRuns**](docs/Api/AmICitedSiteAuditApi.md#listsiteauditruns) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs | List Site Audit Runs
*AmICitedSiteAuditApi* | [**quoteSiteAudit**](docs/Api/AmICitedSiteAuditApi.md#quotesiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/quotes | Quote Site Audit
*AmICitedSiteAuditApi* | [**readSiteAuditSitemapDiscovery**](docs/Api/AmICitedSiteAuditApi.md#readsiteauditsitemapdiscovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id}/read | Read Site Audit Sitemap Discovery
*AmICitedSiteAuditApi* | [**runSiteAuditNow**](docs/Api/AmICitedSiteAuditApi.md#runsiteauditnow) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/run-now | Run Site Audit Now
*AmICitedSiteAuditApi* | [**stopSiteAudit**](docs/Api/AmICitedSiteAuditApi.md#stopsiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/stop | Stop Site Audit
*AmICitedSiteAuditAnchorSearchApi* | [**getAnchorSearchAnalysis**](docs/Api/AmICitedSiteAuditAnchorSearchApi.md#getanchorsearchanalysis) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses/{analysis_id} | Get Anchor Search Analysis
*AmICitedSiteAuditAnchorSearchApi* | [**getSiteAuditAnchorSearchReport**](docs/Api/AmICitedSiteAuditAnchorSearchApi.md#getsiteauditanchorsearchreport) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-report | Get Site Audit Anchor Search Report
*AmICitedSiteAuditAnchorSearchApi* | [**startAnchorSearchAnalysis**](docs/Api/AmICitedSiteAuditAnchorSearchApi.md#startanchorsearchanalysis) | **POST** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses | Start Anchor Search Analysis
*AmICitedSitemapFreshnessApi* | [**getFreshnessChanges**](docs/Api/AmICitedSitemapFreshnessApi.md#getfreshnesschanges) | **GET** /v2/amicited/domains/{domain_id}/freshness/changes | Get Freshness Changes
*AmICitedSitemapFreshnessApi* | [**getFreshnessDirectories**](docs/Api/AmICitedSitemapFreshnessApi.md#getfreshnessdirectories) | **GET** /v2/amicited/domains/{domain_id}/freshness/directories | Get Freshness Directories
*AmICitedSitemapFreshnessApi* | [**getFreshnessHosts**](docs/Api/AmICitedSitemapFreshnessApi.md#getfreshnesshosts) | **GET** /v2/amicited/domains/{domain_id}/freshness/hosts | Get Freshness Hosts
*AmICitedSitemapFreshnessApi* | [**getFreshnessOrganicPositionImpact**](docs/Api/AmICitedSitemapFreshnessApi.md#getfreshnessorganicpositionimpact) | **GET** /v2/amicited/domains/{domain_id}/freshness/organic-position-impact | Get Freshness Organic Position Impact
*AmICitedSitemapFreshnessApi* | [**getFreshnessPositionImpact**](docs/Api/AmICitedSitemapFreshnessApi.md#getfreshnesspositionimpact) | **GET** /v2/amicited/domains/{domain_id}/freshness/position-impact | Get Freshness Position Impact
*AmICitedSitemapFreshnessApi* | [**getFreshnessTimeline**](docs/Api/AmICitedSitemapFreshnessApi.md#getfreshnesstimeline) | **GET** /v2/amicited/domains/{domain_id}/freshness/timeline | Get Freshness Timeline
*AmICitedSitemapFreshnessApi* | [**recheckFreshnessHost**](docs/Api/AmICitedSitemapFreshnessApi.md#recheckfreshnesshost) | **POST** /v2/amicited/domains/{domain_id}/freshness/recheck | Recheck Freshness Host
*AmICitedSourcesApi* | [**listAmicitedSources**](docs/Api/AmICitedSourcesApi.md#listamicitedsources) | **GET** /v2/amicited/sources | List Amicited Sources
*AmICitedSourcesApi* | [**listTopCitedDomains**](docs/Api/AmICitedSourcesApi.md#listtopciteddomains) | **GET** /v2/amicited/sources/top-domains | List Top Cited Domains
*AmICitedSourcesApi* | [**searchCitedHosts**](docs/Api/AmICitedSourcesApi.md#searchcitedhosts) | **GET** /v2/amicited/sources/hosts | Search Cited Hosts
*AmICitedStatusPagesApi* | [**createStatusPage**](docs/Api/AmICitedStatusPagesApi.md#createstatuspage) | **POST** /v2/amicited/uptime/status-pages | Create Status Page
*AmICitedStatusPagesApi* | [**deleteStatusPage**](docs/Api/AmICitedStatusPagesApi.md#deletestatuspage) | **DELETE** /v2/amicited/uptime/status-pages/{status_page_id} | Delete Status Page
*AmICitedStatusPagesApi* | [**deleteStatusPageSubscriber**](docs/Api/AmICitedStatusPagesApi.md#deletestatuspagesubscriber) | **DELETE** /v2/amicited/uptime/status-pages/{status_page_id}/subscribers/{subscriber_id} | Delete Status Page Subscriber
*AmICitedStatusPagesApi* | [**getStatusPage**](docs/Api/AmICitedStatusPagesApi.md#getstatuspage) | **GET** /v2/amicited/uptime/status-pages/{status_page_id} | Get Status Page
*AmICitedStatusPagesApi* | [**listStatusPageSubscribers**](docs/Api/AmICitedStatusPagesApi.md#liststatuspagesubscribers) | **GET** /v2/amicited/uptime/status-pages/{status_page_id}/subscribers | List Status Page Subscribers
*AmICitedStatusPagesApi* | [**listStatusPages**](docs/Api/AmICitedStatusPagesApi.md#liststatuspages) | **GET** /v2/amicited/uptime/status-pages | List Status Pages
*AmICitedStatusPagesApi* | [**updateStatusPage**](docs/Api/AmICitedStatusPagesApi.md#updatestatuspage) | **PATCH** /v2/amicited/uptime/status-pages/{status_page_id} | Update Status Page
*AmICitedTagsApi* | [**createAmicitedTag**](docs/Api/AmICitedTagsApi.md#createamicitedtag) | **POST** /v2/amicited/tags | Create Amicited Tag
*AmICitedTagsApi* | [**deleteAmicitedTag**](docs/Api/AmICitedTagsApi.md#deleteamicitedtag) | **DELETE** /v2/amicited/tags/{tag_id} | Delete Amicited Tag
*AmICitedTagsApi* | [**listAmicitedTags**](docs/Api/AmICitedTagsApi.md#listamicitedtags) | **GET** /v2/amicited/tags | List Amicited Tags
*AmICitedTagsApi* | [**updateAmicitedTag**](docs/Api/AmICitedTagsApi.md#updateamicitedtag) | **PUT** /v2/amicited/tags/{tag_id} | Update Amicited Tag
*AmICitedUptimeApi* | [**acknowledgeHeartbeatIncident**](docs/Api/AmICitedUptimeApi.md#acknowledgeheartbeatincident) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id}/acknowledge | Acknowledge Heartbeat Incident
*AmICitedUptimeApi* | [**acknowledgeUptimeIncident**](docs/Api/AmICitedUptimeApi.md#acknowledgeuptimeincident) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id}/acknowledge | Acknowledge Uptime Incident
*AmICitedUptimeApi* | [**createHeartbeatMonitor**](docs/Api/AmICitedUptimeApi.md#createheartbeatmonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats | Create Heartbeat Monitor
*AmICitedUptimeApi* | [**createMaintenanceWindow**](docs/Api/AmICitedUptimeApi.md#createmaintenancewindow) | **POST** /v2/amicited/uptime/maintenance-windows | Create Maintenance Window
*AmICitedUptimeApi* | [**createUptimeMonitor**](docs/Api/AmICitedUptimeApi.md#createuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors | Create Uptime Monitor
*AmICitedUptimeApi* | [**deleteHeartbeatMonitor**](docs/Api/AmICitedUptimeApi.md#deleteheartbeatmonitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Delete Heartbeat Monitor
*AmICitedUptimeApi* | [**deleteMaintenanceWindow**](docs/Api/AmICitedUptimeApi.md#deletemaintenancewindow) | **DELETE** /v2/amicited/uptime/maintenance-windows/{window_id} | Delete Maintenance Window
*AmICitedUptimeApi* | [**deleteUptimeMonitor**](docs/Api/AmICitedUptimeApi.md#deleteuptimemonitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Delete Uptime Monitor
*AmICitedUptimeApi* | [**enableHeartbeatBadge**](docs/Api/AmICitedUptimeApi.md#enableheartbeatbadge) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Enable Heartbeat Badge
*AmICitedUptimeApi* | [**enableUptimeBadge**](docs/Api/AmICitedUptimeApi.md#enableuptimebadge) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Enable Uptime Badge
*AmICitedUptimeApi* | [**getDomainUptimeIncidents**](docs/Api/AmICitedUptimeApi.md#getdomainuptimeincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/incidents | Get Domain Uptime Incidents
*AmICitedUptimeApi* | [**getHeartbeatDaily**](docs/Api/AmICitedUptimeApi.md#getheartbeatdaily) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/daily | Get Heartbeat Daily
*AmICitedUptimeApi* | [**getHeartbeatIncidents**](docs/Api/AmICitedUptimeApi.md#getheartbeatincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents | Get Heartbeat Incidents
*AmICitedUptimeApi* | [**getHeartbeatIntraday**](docs/Api/AmICitedUptimeApi.md#getheartbeatintraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/intraday | Get Heartbeat Intraday
*AmICitedUptimeApi* | [**getHeartbeatMonitor**](docs/Api/AmICitedUptimeApi.md#getheartbeatmonitor) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Get Heartbeat Monitor
*AmICitedUptimeApi* | [**getPublicUptimeBadge**](docs/Api/AmICitedUptimeApi.md#getpublicuptimebadge) | **GET** /v2/public/amicited/uptime/badge/{badge_token}.svg | Get Public Uptime Badge
*AmICitedUptimeApi* | [**getPublicUptimeChart24h**](docs/Api/AmICitedUptimeApi.md#getpublicuptimechart24h) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-24h.svg | Get Public Uptime Chart 24H
*AmICitedUptimeApi* | [**getPublicUptimeChart90d**](docs/Api/AmICitedUptimeApi.md#getpublicuptimechart90d) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-90d.svg | Get Public Uptime Chart 90D
*AmICitedUptimeApi* | [**getUptimeCheckCounts**](docs/Api/AmICitedUptimeApi.md#getuptimecheckcounts) | **GET** /v2/amicited/domains/{domain_id}/uptime/check-counts | Get Uptime Check Counts
*AmICitedUptimeApi* | [**getUptimeDaily**](docs/Api/AmICitedUptimeApi.md#getuptimedaily) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/daily | Get Uptime Daily
*AmICitedUptimeApi* | [**getUptimeIncidents**](docs/Api/AmICitedUptimeApi.md#getuptimeincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents | Get Uptime Incidents
*AmICitedUptimeApi* | [**getUptimeIntraday**](docs/Api/AmICitedUptimeApi.md#getuptimeintraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/intraday | Get Uptime Intraday
*AmICitedUptimeApi* | [**getUptimeRecentChecks**](docs/Api/AmICitedUptimeApi.md#getuptimerecentchecks) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/checks | Get Uptime Recent Checks
*AmICitedUptimeApi* | [**getUptimeSlaReport**](docs/Api/AmICitedUptimeApi.md#getuptimeslareport) | **GET** /v2/amicited/uptime/sla-report | Get Uptime Sla Report
*AmICitedUptimeApi* | [**getUptimeSummary**](docs/Api/AmICitedUptimeApi.md#getuptimesummary) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/summary | Get Uptime Summary
*AmICitedUptimeApi* | [**getUptimeTechnicalHealth**](docs/Api/AmICitedUptimeApi.md#getuptimetechnicalhealth) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/health | Get Uptime Technical Health
*AmICitedUptimeApi* | [**getUptimeTimeseries**](docs/Api/AmICitedUptimeApi.md#getuptimetimeseries) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/timeseries | Get Uptime Timeseries
*AmICitedUptimeApi* | [**heartbeatBadgeChart24h**](docs/Api/AmICitedUptimeApi.md#heartbeatbadgechart24h) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-24h.svg | Heartbeat Badge Chart 24H
*AmICitedUptimeApi* | [**heartbeatBadgeChart90d**](docs/Api/AmICitedUptimeApi.md#heartbeatbadgechart90d) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-90d.svg | Heartbeat Badge Chart 90D
*AmICitedUptimeApi* | [**heartbeatBadgeWidget**](docs/Api/AmICitedUptimeApi.md#heartbeatbadgewidget) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/widget.svg | Heartbeat Badge Widget
*AmICitedUptimeApi* | [**heartbeatChart24h**](docs/Api/AmICitedUptimeApi.md#heartbeatchart24h) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-24h.svg | Heartbeat Chart 24H
*AmICitedUptimeApi* | [**heartbeatChart90d**](docs/Api/AmICitedUptimeApi.md#heartbeatchart90d) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-90d.svg | Heartbeat Chart 90D
*AmICitedUptimeApi* | [**heartbeatPixel**](docs/Api/AmICitedUptimeApi.md#heartbeatpixel) | **GET** /v2/amicited/heartbeat/{ping_token}/pixel.gif | Heartbeat Pixel
*AmICitedUptimeApi* | [**heartbeatWidget**](docs/Api/AmICitedUptimeApi.md#heartbeatwidget) | **GET** /v2/amicited/heartbeat/{ping_token}/widget.svg | Heartbeat Widget
*AmICitedUptimeApi* | [**listHeartbeatMonitors**](docs/Api/AmICitedUptimeApi.md#listheartbeatmonitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats | List Heartbeat Monitors
*AmICitedUptimeApi* | [**listMaintenanceWindows**](docs/Api/AmICitedUptimeApi.md#listmaintenancewindows) | **GET** /v2/amicited/uptime/maintenance-windows | List Maintenance Windows
*AmICitedUptimeApi* | [**listUptimeMonitors**](docs/Api/AmICitedUptimeApi.md#listuptimemonitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors | List Uptime Monitors
*AmICitedUptimeApi* | [**pauseUptimeMonitor**](docs/Api/AmICitedUptimeApi.md#pauseuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/pause | Pause Uptime Monitor
*AmICitedUptimeApi* | [**pingHeartbeatGet**](docs/Api/AmICitedUptimeApi.md#pingheartbeatget) | **GET** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Get
*AmICitedUptimeApi* | [**pingHeartbeatPost**](docs/Api/AmICitedUptimeApi.md#pingheartbeatpost) | **POST** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Post
*AmICitedUptimeApi* | [**resetHeartbeatToken**](docs/Api/AmICitedUptimeApi.md#resetheartbeattoken) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/reset-token | Reset Heartbeat Token
*AmICitedUptimeApi* | [**resumeUptimeMonitor**](docs/Api/AmICitedUptimeApi.md#resumeuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/resume | Resume Uptime Monitor
*AmICitedUptimeApi* | [**revokeHeartbeatBadge**](docs/Api/AmICitedUptimeApi.md#revokeheartbeatbadge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Revoke Heartbeat Badge
*AmICitedUptimeApi* | [**revokeUptimeBadge**](docs/Api/AmICitedUptimeApi.md#revokeuptimebadge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Revoke Uptime Badge
*AmICitedUptimeApi* | [**setHeartbeatIncidentComment**](docs/Api/AmICitedUptimeApi.md#setheartbeatincidentcomment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id} | Set Heartbeat Incident Comment
*AmICitedUptimeApi* | [**setUptimeIncidentComment**](docs/Api/AmICitedUptimeApi.md#setuptimeincidentcomment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id} | Set Uptime Incident Comment
*AmICitedUptimeApi* | [**testUptimeAlertChannel**](docs/Api/AmICitedUptimeApi.md#testuptimealertchannel) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/alert-channels/test | Test Uptime Alert Channel
*AmICitedUptimeApi* | [**unsubscribeUptimeAlerts**](docs/Api/AmICitedUptimeApi.md#unsubscribeuptimealerts) | **GET** /v2/amicited/uptime/unsubscribe | Unsubscribe Uptime Alerts
*AmICitedUptimeApi* | [**updateHeartbeatMonitor**](docs/Api/AmICitedUptimeApi.md#updateheartbeatmonitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Update Heartbeat Monitor
*AmICitedUptimeApi* | [**updateMaintenanceWindow**](docs/Api/AmICitedUptimeApi.md#updatemaintenancewindow) | **PATCH** /v2/amicited/uptime/maintenance-windows/{window_id} | Update Maintenance Window
*AmICitedUptimeApi* | [**updateUptimeMonitor**](docs/Api/AmICitedUptimeApi.md#updateuptimemonitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Update Uptime Monitor
*AmICitedUsageApi* | [**getAmicitedUsage**](docs/Api/AmICitedUsageApi.md#getamicitedusage) | **GET** /v2/amicited/usage | Get Amicited Usage
*AmICitedVisitorBehaviourApi* | [**getClarityOverview**](docs/Api/AmICitedVisitorBehaviourApi.md#getclarityoverview) | **GET** /v2/amicited/ux-analytics/overview | Get Clarity Overview
*AmICitedVisitorBehaviourApi* | [**getClarityPageTrend**](docs/Api/AmICitedVisitorBehaviourApi.md#getclaritypagetrend) | **GET** /v2/amicited/ux-analytics/page-trend | Get Clarity Page Trend
*AmICitedVisitorBehaviourApi* | [**getClarityPages**](docs/Api/AmICitedVisitorBehaviourApi.md#getclaritypages) | **GET** /v2/amicited/ux-analytics/pages | Get Clarity Pages
*AmICitedWaterfallApi* | [**getClickWaterfall**](docs/Api/AmICitedWaterfallApi.md#getclickwaterfall) | **GET** /v2/amicited/waterfall/clicks | Get Click Waterfall
*AmICitedWorkspaceOverviewApi* | [**getAmicitedWorkspaceOverview**](docs/Api/AmICitedWorkspaceOverviewApi.md#getamicitedworkspaceoverview) | **GET** /v2/amicited/workspace-overview | Get Amicited Workspace Overview
*ApiKeysApi* | [**bulkDeleteApiKeys**](docs/Api/ApiKeysApi.md#bulkdeleteapikeys) | **POST** /v2/api_keys/delete | Bulk Delete Api Keys
*ApiKeysApi* | [**bulkUpdateApiKeys**](docs/Api/ApiKeysApi.md#bulkupdateapikeys) | **PUT** /v2/api_keys/update | Bulk Update Api Keys
*ApiKeysApi* | [**createApiKey**](docs/Api/ApiKeysApi.md#createapikey) | **POST** /v2/api_keys/create | Create Api Key
*ApiKeysApi* | [**deleteApiKey**](docs/Api/ApiKeysApi.md#deleteapikey) | **DELETE** /v2/api_keys/{api_key_id} | Delete Api Key
*ApiKeysApi* | [**searchApiKey**](docs/Api/ApiKeysApi.md#searchapikey) | **POST** /v2/api_keys/search | Search Api Key
*ApiKeysApi* | [**updateApiKey**](docs/Api/ApiKeysApi.md#updateapikey) | **PUT** /v2/api_keys/{api_key_id} | Update Api Key
*AsanaApi* | [**getAsanaProjectTasks**](docs/Api/AsanaApi.md#getasanaprojecttasks) | **GET** /v2/integrations/asana/{integration_id}/projects/{project_gid}/tasks | Get Asana Project Tasks
*AsanaApi* | [**getAsanaProjects**](docs/Api/AsanaApi.md#getasanaprojects) | **GET** /v2/integrations/asana/{integration_id}/projects | Get Asana Projects
*AsanaApi* | [**getAsanaUsers**](docs/Api/AsanaApi.md#getasanausers) | **GET** /v2/integrations/asana/{integration_id}/users | Get Asana Users
*AsanaApi* | [**getAsanaWorkspaces**](docs/Api/AsanaApi.md#getasanaworkspaces) | **GET** /v2/integrations/asana/ | Get Asana Workspaces
*AtlassianApi* | [**deleteJiraWebhook**](docs/Api/AtlassianApi.md#deletejirawebhook) | **DELETE** /v2/integrations/atlassian/jira/webhooks/{webhook_id} | Delete Jira Webhook
*AtlassianApi* | [**getConfluencePages**](docs/Api/AtlassianApi.md#getconfluencepages) | **GET** /v2/integrations/atlassian/confluence/spaces/{space_key}/pages | Get Confluence Pages
*AtlassianApi* | [**getConfluenceSpaces**](docs/Api/AtlassianApi.md#getconfluencespaces) | **GET** /v2/integrations/atlassian/confluence/spaces | Get Confluence Spaces
*AtlassianApi* | [**getJiraAssignees**](docs/Api/AtlassianApi.md#getjiraassignees) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/assignees | Get Jira Assignees
*AtlassianApi* | [**getJiraIssues**](docs/Api/AtlassianApi.md#getjiraissues) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/issues | Get Jira Issues
*AtlassianApi* | [**getJiraProjects**](docs/Api/AtlassianApi.md#getjiraprojects) | **GET** /v2/integrations/atlassian/jira/projects | Get Jira Projects
*AtlassianApi* | [**getJiraTransitions**](docs/Api/AtlassianApi.md#getjiratransitions) | **GET** /v2/integrations/atlassian/jira/issues/{issue_key}/transitions | Get Jira Transitions
*AtlassianApi* | [**listJiraWebhooks**](docs/Api/AtlassianApi.md#listjirawebhooks) | **GET** /v2/integrations/atlassian/jira/webhooks | List Jira Webhooks
*ChatbotsApi* | [**bulkDeleteChatbots**](docs/Api/ChatbotsApi.md#bulkdeletechatbots) | **POST** /v2/chatbots/delete | Bulk Delete Chatbots
*ChatbotsApi* | [**bulkUpdateChatbots**](docs/Api/ChatbotsApi.md#bulkupdatechatbots) | **PUT** /v2/chatbots/update | Bulk Update Chatbots
*ChatbotsApi* | [**createChatbot**](docs/Api/ChatbotsApi.md#createchatbot) | **POST** /v2/chatbots/create | Create Chatbot
*ChatbotsApi* | [**deleteChatbot**](docs/Api/ChatbotsApi.md#deletechatbot) | **DELETE** /v2/chatbots/{chatbot_id} | Delete Chatbot
*ChatbotsApi* | [**getChatbot**](docs/Api/ChatbotsApi.md#getchatbot) | **GET** /v2/chatbots/{chatbot_id} | Get Chatbot
*ChatbotsApi* | [**searchChatbots**](docs/Api/ChatbotsApi.md#searchchatbots) | **POST** /v2/chatbots/ | Search Chatbots
*ChatbotsApi* | [**updateChatbot**](docs/Api/ChatbotsApi.md#updatechatbot) | **PUT** /v2/chatbots/{chatbot_id} | Update Chatbot
*ClickUpApi* | [**getClickupSpaces**](docs/Api/ClickUpApi.md#getclickupspaces) | **GET** /v2/integrations/clickup/{integration_id}/spaces | Get Clickup Spaces
*ClickUpApi* | [**getClickupWorkspaces**](docs/Api/ClickUpApi.md#getclickupworkspaces) | **GET** /v2/integrations/clickup/ | Get Clickup Workspaces
*CreditsApi* | [**getCreditBalance**](docs/Api/CreditsApi.md#getcreditbalance) | **GET** /v2/credits/balance | Get Credit Balance
*CreditsApi* | [**getCreditSettings**](docs/Api/CreditsApi.md#getcreditsettings) | **GET** /v2/credits/settings | Get Credit Settings
*CreditsApi* | [**getDailyChartData**](docs/Api/CreditsApi.md#getdailychartdata) | **POST** /v2/credits/daily/chart | Get Daily Chart Data
*CreditsApi* | [**getDailyFlowChartData**](docs/Api/CreditsApi.md#getdailyflowchartdata) | **POST** /v2/credits/daily/flow_chart | Get Daily Flow Chart Data
*CreditsApi* | [**getWorkspaceCreditBalance**](docs/Api/CreditsApi.md#getworkspacecreditbalance) | **GET** /v2/credits/workspace_balance | Get Workspace Credit Balance
*CreditsApi* | [**searchCreditTransactions**](docs/Api/CreditsApi.md#searchcredittransactions) | **POST** /v2/credits/search | Search Credit Transactions
*CreditsApi* | [**searchDailyCreditTransactions**](docs/Api/CreditsApi.md#searchdailycredittransactions) | **POST** /v2/credits/search_daily | Search Daily Credit Transactions
*CreditsApi* | [**updateAutoRecharge**](docs/Api/CreditsApi.md#updateautorecharge) | **PUT** /v2/credits/auto-recharge | Update Auto Recharge
*CreditsApi* | [**updateCreditAlert**](docs/Api/CreditsApi.md#updatecreditalert) | **PUT** /v2/credits/alert | Update Credit Alert
*CustomModelsApi* | [**bulkDeleteCustomModels**](docs/Api/CustomModelsApi.md#bulkdeletecustommodels) | **POST** /v2/custom-models/delete | Bulk Delete Custom Models
*CustomModelsApi* | [**createCustomModel**](docs/Api/CustomModelsApi.md#createcustommodel) | **POST** /v2/custom-models/create | Create Custom Model
*CustomModelsApi* | [**deleteCustomModel**](docs/Api/CustomModelsApi.md#deletecustommodel) | **DELETE** /v2/custom-models/{custom_model_id} | Delete Custom Model
*CustomModelsApi* | [**listOllamaModels**](docs/Api/CustomModelsApi.md#listollamamodels) | **POST** /v2/custom-models/list-ollama-models | List Ollama Models
*CustomModelsApi* | [**searchCustomModels**](docs/Api/CustomModelsApi.md#searchcustommodels) | **POST** /v2/custom-models/search | Search Custom Models
*CustomModelsApi* | [**updateCustomModel**](docs/Api/CustomModelsApi.md#updatecustommodel) | **PUT** /v2/custom-models/{custom_model_id} | Update Custom Model
*DefaultApi* | [**deleteBranding**](docs/Api/DefaultApi.md#deletebranding) | **DELETE** /v2/settings/branding | Delete Branding
*DefaultApi* | [**getBranding**](docs/Api/DefaultApi.md#getbranding) | **GET** /v2/settings/branding | Get Branding
*DefaultApi* | [**getPublicBranding**](docs/Api/DefaultApi.md#getpublicbranding) | **GET** /v2/settings/branding/public | Get Public Branding
*DefaultApi* | [**updateBranding**](docs/Api/DefaultApi.md#updatebranding) | **PUT** /v2/settings/branding | Update Branding
*DocumentsApi* | [**bulkDeleteDocumentCategories**](docs/Api/DocumentsApi.md#bulkdeletedocumentcategories) | **POST** /v2/documents/categories/delete | Bulk Delete Document Categories
*DocumentsApi* | [**bulkDeleteDocuments**](docs/Api/DocumentsApi.md#bulkdeletedocuments) | **POST** /v2/documents/delete | Bulk Delete Documents
*DocumentsApi* | [**bulkDeleteFaqs**](docs/Api/DocumentsApi.md#bulkdeletefaqs) | **POST** /v2/documents/faqs/delete | Bulk Delete Faqs
*DocumentsApi* | [**bulkUpdateDocuments**](docs/Api/DocumentsApi.md#bulkupdatedocuments) | **PUT** /v2/documents/update | Bulk Update Documents
*DocumentsApi* | [**bulkUpdateFaqs**](docs/Api/DocumentsApi.md#bulkupdatefaqs) | **PUT** /v2/documents/faqs/update | Bulk Update Faqs
*DocumentsApi* | [**createDocumentCategory**](docs/Api/DocumentsApi.md#createdocumentcategory) | **POST** /v2/documents/categories/create | Create Document Category
*DocumentsApi* | [**createFaq**](docs/Api/DocumentsApi.md#createfaq) | **POST** /v2/documents/faqs/create | Create Faq
*DocumentsApi* | [**deleteDocument**](docs/Api/DocumentsApi.md#deletedocument) | **DELETE** /v2/documents/{doc_id} | Delete Document
*DocumentsApi* | [**deleteDocumentCategory**](docs/Api/DocumentsApi.md#deletedocumentcategory) | **DELETE** /v2/documents/categories/{cat_id} | Delete Document Category
*DocumentsApi* | [**deleteFaq**](docs/Api/DocumentsApi.md#deletefaq) | **DELETE** /v2/documents/faqs/{faq_id} | Delete Faq
*DocumentsApi* | [**downloadBinaryDocument**](docs/Api/DocumentsApi.md#downloadbinarydocument) | **GET** /v2/documents/download/binary/{doc_id} | Download Binary Document
*DocumentsApi* | [**downloadTextDocument**](docs/Api/DocumentsApi.md#downloadtextdocument) | **GET** /v2/documents/download/text/{doc_id} | Download Text Document
*DocumentsApi* | [**importFaq**](docs/Api/DocumentsApi.md#importfaq) | **POST** /v2/documents/faqs/import | Import Faq
*DocumentsApi* | [**searchDocumentCategories**](docs/Api/DocumentsApi.md#searchdocumentcategories) | **POST** /v2/documents/categories/search | Search Document Categories
*DocumentsApi* | [**searchDocuments**](docs/Api/DocumentsApi.md#searchdocuments) | **POST** /v2/documents/search | Search Documents
*DocumentsApi* | [**searchFaqs**](docs/Api/DocumentsApi.md#searchfaqs) | **POST** /v2/documents/faqs/search | Search Faqs
*DocumentsApi* | [**updateDocument**](docs/Api/DocumentsApi.md#updatedocument) | **PUT** /v2/documents/{doc_id} | Update Document
*DocumentsApi* | [**updateDocumentCategory**](docs/Api/DocumentsApi.md#updatedocumentcategory) | **PUT** /v2/documents/categories/{cat_id} | Update Document Category
*DocumentsApi* | [**updateFaq**](docs/Api/DocumentsApi.md#updatefaq) | **PUT** /v2/documents/faqs/{faq_id} | Update Faq
*DocumentsApi* | [**uploadFromUrlDocument**](docs/Api/DocumentsApi.md#uploadfromurldocument) | **POST** /v2/documents/upload-from-url/{cat_id} | Upload From Url Document
*DocumentsApi* | [**uploadMemoryDocument**](docs/Api/DocumentsApi.md#uploadmemorydocument) | **POST** /v2/documents/upload/{cat_id} | Upload Memory Document
*EmailMarketingApi* | [**confirmMarketingUnsubscribe**](docs/Api/EmailMarketingApi.md#confirmmarketingunsubscribe) | **GET** /v2/public/email-marketing/unsubscribe/{token} | Confirm Marketing Unsubscribe
*EmailMarketingApi* | [**getMarketingConsent**](docs/Api/EmailMarketingApi.md#getmarketingconsent) | **GET** /v2/email-marketing/consent | Get Marketing Consent
*EmailMarketingApi* | [**importContactList**](docs/Api/EmailMarketingApi.md#importcontactlist) | **POST** /v2/email-marketing/lists | Import Contact List
*EmailMarketingApi* | [**importMarketingOptOuts**](docs/Api/EmailMarketingApi.md#importmarketingoptouts) | **POST** /v2/email-marketing/opt-outs | Import Marketing Opt Outs
*EmailMarketingApi* | [**launchSend**](docs/Api/EmailMarketingApi.md#launchsend) | **POST** /v2/email-marketing/sends | Launch Send
*EmailMarketingApi* | [**listContactLists**](docs/Api/EmailMarketingApi.md#listcontactlists) | **GET** /v2/email-marketing/lists | List Contact Lists
*EmailMarketingApi* | [**listSendDeliveries**](docs/Api/EmailMarketingApi.md#listsenddeliveries) | **GET** /v2/email-marketing/sends/{send_id}/deliveries | List Send Deliveries
*EmailMarketingApi* | [**listSends**](docs/Api/EmailMarketingApi.md#listsends) | **GET** /v2/email-marketing/sends | List Sends
*EmailMarketingApi* | [**previewSendAudience**](docs/Api/EmailMarketingApi.md#previewsendaudience) | **POST** /v2/email-marketing/sends/preview | Preview Send Audience
*EmailMarketingApi* | [**setMarketingConsent**](docs/Api/EmailMarketingApi.md#setmarketingconsent) | **PUT** /v2/email-marketing/consent | Set Marketing Consent
*EmailMarketingApi* | [**unsubscribeMarketing**](docs/Api/EmailMarketingApi.md#unsubscribemarketing) | **POST** /v2/public/email-marketing/unsubscribe/{token} | Unsubscribe Marketing
*FineTuningsApi* | [**deleteFileFt**](docs/Api/FineTuningsApi.md#deletefileft) | **DELETE** /v2/photo_ai/files/{file_key} | Delete File Ft
*FineTuningsApi* | [**generateImagePrompt**](docs/Api/FineTuningsApi.md#generateimageprompt) | **POST** /v2/photo_ai/inference/images/generate-prompt | Generate Image Prompt
*FineTuningsApi* | [**generateImages**](docs/Api/FineTuningsApi.md#generateimages) | **POST** /v2/photo_ai/inference/images | Generate Images
*FineTuningsApi* | [**getFileFt**](docs/Api/FineTuningsApi.md#getfileft) | **GET** /v2/photo_ai/files/{file_key} | Get File Ft
*FineTuningsApi* | [**getInferenceResults**](docs/Api/FineTuningsApi.md#getinferenceresults) | **GET** /v2/photo_ai/inference/results/{inference_id} | Get Inference Results
*FineTuningsApi* | [**handleReplicateInferenceWebhook**](docs/Api/FineTuningsApi.md#handlereplicateinferencewebhook) | **POST** /v2/photo_ai/webhooks/replicate/inference | Handle Replicate Inference Webhook
*FineTuningsApi* | [**searchInferenceHistory**](docs/Api/FineTuningsApi.md#searchinferencehistory) | **POST** /v2/photo_ai/inference/history | Search Inference History
*FineTuningsApi* | [**uploadGeneratedVideoToVimeo**](docs/Api/FineTuningsApi.md#uploadgeneratedvideotovimeo) | **POST** /v2/photo_ai/inference/upload-to-vimeo | Upload Generated Video To Vimeo
*FineTuningsApi* | [**uploadImageFt**](docs/Api/FineTuningsApi.md#uploadimageft) | **POST** /v2/photo_ai/files/{ft_type}/upload | Upload Image Ft
*FlowAssistantV3Api* | [**createV3FlowAssistantSession**](docs/Api/FlowAssistantV3Api.md#createv3flowassistantsession) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session
*FlowAssistantV3Api* | [**invokeV3FlowAssistantResponse**](docs/Api/FlowAssistantV3Api.md#invokev3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response
*FlowAssistantV3Api* | [**pollUiElementAssistant**](docs/Api/FlowAssistantV3Api.md#polluielementassistant) | **POST** /v3/flow-assistants/ui-element/{session_id}/events/{from_timestamp} | Poll Ui Element Assistant
*FlowAssistantV3Api* | [**pollV3FlowAssistantResponse**](docs/Api/FlowAssistantV3Api.md#pollv3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response
*FlowAssistantV3Api* | [**startUiElementAssistant**](docs/Api/FlowAssistantV3Api.md#startuielementassistant) | **POST** /v3/flow-assistants/ui-element | Start Ui Element Assistant
*FlowBatchApi* | [**addRows**](docs/Api/FlowBatchApi.md#addrows) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows | Add Rows
*FlowBatchApi* | [**addRows_0**](docs/Api/FlowBatchApi.md#addrows_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows | Add Rows
*FlowBatchApi* | [**createBatchRun**](docs/Api/FlowBatchApi.md#createbatchrun) | **POST** /v2/flows/{flow_id}/batch | Create Batch Run
*FlowBatchApi* | [**createBatchRun_0**](docs/Api/FlowBatchApi.md#createbatchrun_0) | **POST** /v2/flows/{flow_id}/batch | Create Batch Run
*FlowBatchApi* | [**deleteBatchRun**](docs/Api/FlowBatchApi.md#deletebatchrun) | **DELETE** /v2/flows/{flow_id}/batch/{batch_run_id} | Delete Batch Run
*FlowBatchApi* | [**deleteBatchRun_0**](docs/Api/FlowBatchApi.md#deletebatchrun_0) | **DELETE** /v2/flows/{flow_id}/batch/{batch_run_id} | Delete Batch Run
*FlowBatchApi* | [**deleteRow**](docs/Api/FlowBatchApi.md#deleterow) | **DELETE** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id} | Delete Row
*FlowBatchApi* | [**deleteRow_0**](docs/Api/FlowBatchApi.md#deleterow_0) | **DELETE** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id} | Delete Row
*FlowBatchApi* | [**executeBatch**](docs/Api/FlowBatchApi.md#executebatch) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/execute | Execute Batch
*FlowBatchApi* | [**executeBatch_0**](docs/Api/FlowBatchApi.md#executebatch_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/execute | Execute Batch
*FlowBatchApi* | [**executeFiltered**](docs/Api/FlowBatchApi.md#executefiltered) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/execute-filtered | Execute Filtered
*FlowBatchApi* | [**executeFiltered_0**](docs/Api/FlowBatchApi.md#executefiltered_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/execute-filtered | Execute Filtered
*FlowBatchApi* | [**executeRow**](docs/Api/FlowBatchApi.md#executerow) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id}/execute | Execute Row
*FlowBatchApi* | [**executeRow_0**](docs/Api/FlowBatchApi.md#executerow_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id}/execute | Execute Row
*FlowBatchApi* | [**exportXlsx**](docs/Api/FlowBatchApi.md#exportxlsx) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-xlsx | Export Xlsx
*FlowBatchApi* | [**exportXlsx_0**](docs/Api/FlowBatchApi.md#exportxlsx_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-xlsx | Export Xlsx
*FlowBatchApi* | [**getBatchRun**](docs/Api/FlowBatchApi.md#getbatchrun) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id} | Get Batch Run
*FlowBatchApi* | [**getBatchRun_0**](docs/Api/FlowBatchApi.md#getbatchrun_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id} | Get Batch Run
*FlowBatchApi* | [**getExportCsvStatus**](docs/Api/FlowBatchApi.md#getexportcsvstatus) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv/{task_id} | Get Export Csv Status
*FlowBatchApi* | [**getExportCsvStatus_0**](docs/Api/FlowBatchApi.md#getexportcsvstatus_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv/{task_id} | Get Export Csv Status
*FlowBatchApi* | [**getExportZipStatus**](docs/Api/FlowBatchApi.md#getexportzipstatus) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip/{task_id} | Get Export Zip Status
*FlowBatchApi* | [**getExportZipStatus_0**](docs/Api/FlowBatchApi.md#getexportzipstatus_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip/{task_id} | Get Export Zip Status
*FlowBatchApi* | [**importCsv**](docs/Api/FlowBatchApi.md#importcsv) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/import-csv | Import Csv
*FlowBatchApi* | [**importCsv_0**](docs/Api/FlowBatchApi.md#importcsv_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/import-csv | Import Csv
*FlowBatchApi* | [**listBatchRuns**](docs/Api/FlowBatchApi.md#listbatchruns) | **GET** /v2/flows/{flow_id}/batch | List Batch Runs
*FlowBatchApi* | [**listBatchRuns_0**](docs/Api/FlowBatchApi.md#listbatchruns_0) | **GET** /v2/flows/{flow_id}/batch | List Batch Runs
*FlowBatchApi* | [**searchBatchRun**](docs/Api/FlowBatchApi.md#searchbatchrun) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/search | Search Batch Run
*FlowBatchApi* | [**searchBatchRun_0**](docs/Api/FlowBatchApi.md#searchbatchrun_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/search | Search Batch Run
*FlowBatchApi* | [**startExportCsv**](docs/Api/FlowBatchApi.md#startexportcsv) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv | Start Export Csv
*FlowBatchApi* | [**startExportCsv_0**](docs/Api/FlowBatchApi.md#startexportcsv_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv | Start Export Csv
*FlowBatchApi* | [**startExportZip**](docs/Api/FlowBatchApi.md#startexportzip) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip | Start Export Zip
*FlowBatchApi* | [**startExportZip_0**](docs/Api/FlowBatchApi.md#startexportzip_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip | Start Export Zip
*FlowBatchApi* | [**stopAllRows**](docs/Api/FlowBatchApi.md#stopallrows) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/stop-all | Stop All Rows
*FlowBatchApi* | [**stopAllRows_0**](docs/Api/FlowBatchApi.md#stopallrows_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/stop-all | Stop All Rows
*FlowBatchApi* | [**stopRow**](docs/Api/FlowBatchApi.md#stoprow) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id}/stop | Stop Row
*FlowBatchApi* | [**stopRow_0**](docs/Api/FlowBatchApi.md#stoprow_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id}/stop | Stop Row
*FlowBatchApi* | [**updateBatchRun**](docs/Api/FlowBatchApi.md#updatebatchrun) | **PUT** /v2/flows/{flow_id}/batch/{batch_run_id} | Update Batch Run
*FlowBatchApi* | [**updateBatchRun_0**](docs/Api/FlowBatchApi.md#updatebatchrun_0) | **PUT** /v2/flows/{flow_id}/batch/{batch_run_id} | Update Batch Run
*FlowBatchApi* | [**updateRow**](docs/Api/FlowBatchApi.md#updaterow) | **PUT** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id} | Update Row
*FlowBatchApi* | [**updateRow_0**](docs/Api/FlowBatchApi.md#updaterow_0) | **PUT** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id} | Update Row
*FlowMessagesApi* | [**searchFlowMessages**](docs/Api/FlowMessagesApi.md#searchflowmessages) | **POST** /v2/chatbots/search/{session_id} | Search Flow Messages
*FlowSessionsApi* | [**applyImprovedPrompt**](docs/Api/FlowSessionsApi.md#applyimprovedprompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/apply | Apply Improved Prompt
*FlowSessionsApi* | [**deleteChatbotSessionView**](docs/Api/FlowSessionsApi.md#deletechatbotsessionview) | **DELETE** /v2/chatbots/sessions/{session_id} | Delete Chatbot Session View
*FlowSessionsApi* | [**getChartFeedback**](docs/Api/FlowSessionsApi.md#getchartfeedback) | **POST** /v2/chatbots/sessions/charts | Get Chart Feedback
*FlowSessionsApi* | [**getChartSessionDuration**](docs/Api/FlowSessionsApi.md#getchartsessionduration) | **POST** /v2/chatbots/sessions/chart_session_duration | Get Chart Session Duration
*FlowSessionsApi* | [**getChatbotSessionView**](docs/Api/FlowSessionsApi.md#getchatbotsessionview) | **GET** /v2/chatbots/sessions/{session_id} | Get Chatbot Session View
*FlowSessionsApi* | [**getChatbotSessionsCsvExportStatus**](docs/Api/FlowSessionsApi.md#getchatbotsessionscsvexportstatus) | **GET** /v2/chatbots/sessions/search/export-csv/{task_id} | Get Chatbot Sessions Csv Export Status
*FlowSessionsApi* | [**getToolCallsChartFeedback**](docs/Api/FlowSessionsApi.md#gettoolcallschartfeedback) | **POST** /v2/chatbots/sessions/chart_tool_calls | Get Tool Calls Chart Feedback
*FlowSessionsApi* | [**improvePromptFromHistory**](docs/Api/FlowSessionsApi.md#improvepromptfromhistory) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt | Improve Prompt From History
*FlowSessionsApi* | [**pollImprovedPrompt**](docs/Api/FlowSessionsApi.md#pollimprovedprompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/status | Poll Improved Prompt
*FlowSessionsApi* | [**searchChatbotSessionsView**](docs/Api/FlowSessionsApi.md#searchchatbotsessionsview) | **POST** /v2/chatbots/sessions/search | Search Chatbot Sessions View
*FlowSessionsApi* | [**searchFlowEvent**](docs/Api/FlowSessionsApi.md#searchflowevent) | **POST** /v2/chatbots/sessions/search_event | Search Flow Event
*FlowSessionsApi* | [**startChatbotSessionsCsvExport**](docs/Api/FlowSessionsApi.md#startchatbotsessionscsvexport) | **POST** /v2/chatbots/sessions/search/export-csv | Start Chatbot Sessions Csv Export
*FlowSessionsApi* | [**updateChatbotSessionView**](docs/Api/FlowSessionsApi.md#updatechatbotsessionview) | **PUT** /v2/chatbots/sessions/{session_id} | Update Chatbot Session View
*FlowWebhooksApi* | [**executeThirdPartyWebhook**](docs/Api/FlowWebhooksApi.md#executethirdpartywebhook) | **POST** /v2/flows/webhooks/third_party_integrations/{trigger_type} | Execute Third Party Webhook
*FlowWebhooksApi* | [**executeWebhook**](docs/Api/FlowWebhooksApi.md#executewebhook) | **POST** /v2/flows/webhooks/{chatbot_id} | Execute Webhook
*FlowWebhooksApi* | [**executeWebhookFromFlow**](docs/Api/FlowWebhooksApi.md#executewebhookfromflow) | **POST** /v2/flows/webhooks/from_flow/{flow_id} | Execute Webhook From Flow
*FlowWebhooksApi* | [**executeWebhookTriggerGet**](docs/Api/FlowWebhooksApi.md#executewebhooktriggerget) | **GET** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Get
*FlowWebhooksApi* | [**executeWebhookTriggerPost**](docs/Api/FlowWebhooksApi.md#executewebhooktriggerpost) | **POST** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Post
*FlowWebhooksApi* | [**getInstallationMetadata**](docs/Api/FlowWebhooksApi.md#getinstallationmetadata) | **GET** /v2/flows/webhooks/third_party_integrations/installation_metadata | Get Installation Metadata
*FlowWebhooksApi* | [**listWebhookTriggerUrls**](docs/Api/FlowWebhooksApi.md#listwebhooktriggerurls) | **GET** /v2/flows/webhooks/trigger_urls/{flow_id} | List Webhook Trigger Urls
*FlowWebhooksApi* | [**rotateWebhookTriggerUrl**](docs/Api/FlowWebhooksApi.md#rotatewebhooktriggerurl) | **POST** /v2/flows/webhooks/trigger_urls/{flow_id}/rotate | Rotate Webhook Trigger Url
*FlowsApi* | [**bulkDeleteFlows**](docs/Api/FlowsApi.md#bulkdeleteflows) | **POST** /v2/flows/delete | Bulk Delete Flows
*FlowsApi* | [**bulkUpdateFlows**](docs/Api/FlowsApi.md#bulkupdateflows) | **POST** /v2/flows/update | Bulk Update Flows
*FlowsApi* | [**cancelFlowSessionV3**](docs/Api/FlowsApi.md#cancelflowsessionv3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3
*FlowsApi* | [**createChatbotSessionV3**](docs/Api/FlowsApi.md#createchatbotsessionv3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3
*FlowsApi* | [**createFlow**](docs/Api/FlowsApi.md#createflow) | **POST** /v2/flows/create | Create Flow
*FlowsApi* | [**createFlowCategory**](docs/Api/FlowsApi.md#createflowcategory) | **POST** /v2/flows/categories/create | Create Flow Category
*FlowsApi* | [**createFlowCron**](docs/Api/FlowsApi.md#createflowcron) | **POST** /v2/flows/crons/create | Create Flow Cron
*FlowsApi* | [**createFlowSessionV3**](docs/Api/FlowsApi.md#createflowsessionv3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3
*FlowsApi* | [**createMessageFeedbackV3**](docs/Api/FlowsApi.md#createmessagefeedbackv3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3
*FlowsApi* | [**deleteAttachmentV3**](docs/Api/FlowsApi.md#deleteattachmentv3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3
*FlowsApi* | [**deleteFlow**](docs/Api/FlowsApi.md#deleteflow) | **DELETE** /v2/flows/{flow_id} | Delete Flow
*FlowsApi* | [**deleteFlowCategory**](docs/Api/FlowsApi.md#deleteflowcategory) | **DELETE** /v2/flows/categories/{cat_id} | Delete Flow Category
*FlowsApi* | [**deleteFlowCron**](docs/Api/FlowsApi.md#deleteflowcron) | **DELETE** /v2/flows/crons/{flow_id}/{cron_id} | Delete Flow Cron
*FlowsApi* | [**downloadAttachment**](docs/Api/FlowsApi.md#downloadattachment) | **GET** /v2/flows/sessions/{session_id}/attachments/{file_id} | Download attachment
*FlowsApi* | [**executeFlowCron**](docs/Api/FlowsApi.md#executeflowcron) | **POST** /v2/flows/crons/{flow_id}/{cron_id}/execute | Execute Flow Cron
*FlowsApi* | [**fireChatHookV3**](docs/Api/FlowsApi.md#firechathookv3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3
*FlowsApi* | [**generateCommitMessage**](docs/Api/FlowsApi.md#generatecommitmessage) | **POST** /v2/flows/{flow_id}/generate-commit-msg | Generate Commit Message
*FlowsApi* | [**get**](docs/Api/FlowsApi.md#get) | **GET** /v2/flows/{flow_id} | Get
*FlowsApi* | [**getArtefactContentV3**](docs/Api/FlowsApi.md#getartefactcontentv3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content
*FlowsApi* | [**getAttachmentsV3**](docs/Api/FlowsApi.md#getattachmentsv3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3
*FlowsApi* | [**getFlowVersionPromptChanges**](docs/Api/FlowsApi.md#getflowversionpromptchanges) | **GET** /v2/flows/{flow_id}/version_history/{version_nr}/prompt_changes | Get Flow Version Prompt Changes
*FlowsApi* | [**getFlowVersions**](docs/Api/FlowsApi.md#getflowversions) | **GET** /v2/flows/{flow_id}/version_history | Get Flow Versions
*FlowsApi* | [**getInvokedFlowResults**](docs/Api/FlowsApi.md#getinvokedflowresults) | **GET** /v2/flows/{flow_id}/{task_id} | Get Invoked Flow Results
*FlowsApi* | [**getPublicFlow**](docs/Api/FlowsApi.md#getpublicflow) | **GET** /v2/flows/public/{flow_id} | Get Public Flow
*FlowsApi* | [**getTriggerTypes**](docs/Api/FlowsApi.md#gettriggertypes) | **POST** /v2/flows/{flow_id}/triggers | Get Trigger Types
*FlowsApi* | [**goBackV3**](docs/Api/FlowsApi.md#gobackv3) | **POST** /v3/flows/sessions/back | Go Back V3
*FlowsApi* | [**invokeFlow**](docs/Api/FlowsApi.md#invokeflow) | **POST** /v2/flows/{flow_id}/invoke | Invoke Flow
*FlowsApi* | [**invokeFlowResponseV3**](docs/Api/FlowsApi.md#invokeflowresponsev3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3
*FlowsApi* | [**invokeFlowSingleton**](docs/Api/FlowsApi.md#invokeflowsingleton) | **POST** /v2/flows/{flow_id}/invoke_singleton | Invoke Flow Singleton
*FlowsApi* | [**invokeFlowSync**](docs/Api/FlowsApi.md#invokeflowsync) | **POST** /v2/flows/{flow_id}/invoke_sync | Invoke Flow Sync
*FlowsApi* | [**invokeSearchV3**](docs/Api/FlowsApi.md#invokesearchv3) | **POST** /v3/flows/sessions/search | Invoke Search V3
*FlowsApi* | [**pollFlowResponseV3**](docs/Api/FlowsApi.md#pollflowresponsev3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3
*FlowsApi* | [**publishFlow**](docs/Api/FlowsApi.md#publishflow) | **POST** /v2/flows/{flow_id}/publish | Publish Flow
*FlowsApi* | [**restoreFlowVersion**](docs/Api/FlowsApi.md#restoreflowversion) | **POST** /v2/flows/{flow_id}/version_history/{branch}/restore | Restore Flow Version
*FlowsApi* | [**resumeHookV3**](docs/Api/FlowsApi.md#resumehookv3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3
*FlowsApi* | [**search**](docs/Api/FlowsApi.md#search) | **POST** /v2/flows/ | Search
*FlowsApi* | [**searchAll**](docs/Api/FlowsApi.md#searchall) | **POST** /v2/flows/all | Search All
*FlowsApi* | [**searchFlowCategories**](docs/Api/FlowsApi.md#searchflowcategories) | **POST** /v2/flows/categories/search | Search Flow Categories
*FlowsApi* | [**searchFlowCrons**](docs/Api/FlowsApi.md#searchflowcrons) | **POST** /v2/flows/crons/search | Search Flow Crons
*FlowsApi* | [**updateFlow**](docs/Api/FlowsApi.md#updateflow) | **PUT** /v2/flows/{flow_id} | Update Flow
*FlowsApi* | [**updateFlowCategory**](docs/Api/FlowsApi.md#updateflowcategory) | **PUT** /v2/flows/categories/{cat_id} | Update Flow Category
*FlowsApi* | [**updateFlowCron**](docs/Api/FlowsApi.md#updateflowcron) | **PUT** /v2/flows/crons/{flow_id}/{cron_id} | Update Flow Cron
*FlowsApi* | [**updateSessionVariablesV3**](docs/Api/FlowsApi.md#updatesessionvariablesv3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3
*FlowsApi* | [**uploadAttachmentsV3**](docs/Api/FlowsApi.md#uploadattachmentsv3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3
*GatewayApi* | [**resolveIntegrationGatewayToken**](docs/Api/GatewayApi.md#resolveintegrationgatewaytoken) | **GET** /v2/integrations/integrate/gateway/{token} | Resolve an integration gateway token
*GitHubApi* | [**getRepos**](docs/Api/GitHubApi.md#getrepos) | **GET** /v2/integrations/github/repos | Get Repos
*GitLabApi* | [**getBranches**](docs/Api/GitLabApi.md#getbranches) | **GET** /v2/integrations/gitlab/branches | Get Branches
*GitLabApi* | [**getProjects**](docs/Api/GitLabApi.md#getprojects) | **GET** /v2/integrations/gitlab/projects | Get Projects
*GoogleApi* | [**getAllowedDirectories**](docs/Api/GoogleApi.md#getalloweddirectories) | **GET** /v2/integrations/google/allowed_directories | Get Allowed Directories
*GoogleApi* | [**getCalendars**](docs/Api/GoogleApi.md#getcalendars) | **GET** /v2/integrations/google/calendar | Get Calendars
*GoogleApi* | [**getDriveFolders**](docs/Api/GoogleApi.md#getdrivefolders) | **GET** /v2/integrations/google/drive_folders | Get Drive Folders
*GoogleApi* | [**getPickerToken**](docs/Api/GoogleApi.md#getpickertoken) | **GET** /v2/integrations/google/picker_token | Get Picker Token
*GoogleApi* | [**getSheets**](docs/Api/GoogleApi.md#getsheets) | **GET** /v2/integrations/google/sheets/{document_id} | Get Sheets
*GoogleApi* | [**updateAllowedDirectories**](docs/Api/GoogleApi.md#updatealloweddirectories) | **PUT** /v2/integrations/google/allowed_directories | Update Allowed Directories
*HubSpotApi* | [**getActors**](docs/Api/HubSpotApi.md#getactors) | **GET** /v2/integrations/hubspot/actors/ | Get Actors
*ImagesApi* | [**convertImage**](docs/Api/ImagesApi.md#convertimage) | **POST** /v2/images/convert | Convert Image
*ImagesApi* | [**getScreenshot**](docs/Api/ImagesApi.md#getscreenshot) | **POST** /v2/images/screenshot | Get Screenshot
*ImagesApi* | [**optimizeImage**](docs/Api/ImagesApi.md#optimizeimage) | **POST** /v2/images/optimize | Optimize Image
*InstagramApi* | [**getProfileInformation**](docs/Api/InstagramApi.md#getprofileinformation) | **GET** /v2/integrations/instagram/profile_information | Get Profile Information
*IntegrationsApi* | [**completeIntegrationCallback**](docs/Api/IntegrationsApi.md#completeintegrationcallback) | **POST** /v2/integrations/{slug}/complete | Complete Integration Callback
*IntegrationsApi* | [**contentUpdated**](docs/Api/IntegrationsApi.md#contentupdated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated
*IntegrationsApi* | [**createIntegration**](docs/Api/IntegrationsApi.md#createintegration) | **POST** /v2/integrations/{slug}/integrate | Create Integration
*IntegrationsApi* | [**customerDataRequest**](docs/Api/IntegrationsApi.md#customerdatarequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request
*IntegrationsApi* | [**customerRedact**](docs/Api/IntegrationsApi.md#customerredact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact
*IntegrationsApi* | [**deleteIntegration**](docs/Api/IntegrationsApi.md#deleteintegration) | **DELETE** /v2/integrations/{slug}/{integration_id} | Delete Integration
*IntegrationsApi* | [**deleteJiraWebhook**](docs/Api/IntegrationsApi.md#deletejirawebhook) | **DELETE** /v2/integrations/atlassian/jira/webhooks/{webhook_id} | Delete Jira Webhook
*IntegrationsApi* | [**getActors**](docs/Api/IntegrationsApi.md#getactors) | **GET** /v2/integrations/hubspot/actors/ | Get Actors
*IntegrationsApi* | [**getAirtableBases**](docs/Api/IntegrationsApi.md#getairtablebases) | **GET** /v2/integrations/airtable/ | Get Airtable Bases
*IntegrationsApi* | [**getAirtableTables**](docs/Api/IntegrationsApi.md#getairtabletables) | **GET** /v2/integrations/airtable/bases/{base_id}/tables | Get Airtable Tables
*IntegrationsApi* | [**getAllIntegrations**](docs/Api/IntegrationsApi.md#getallintegrations) | **GET** /v2/integrations/all | Get All Integrations
*IntegrationsApi* | [**getAllowedDirectories**](docs/Api/IntegrationsApi.md#getalloweddirectories) | **GET** /v2/integrations/google/allowed_directories | Get Allowed Directories
*IntegrationsApi* | [**getAsanaProjectTasks**](docs/Api/IntegrationsApi.md#getasanaprojecttasks) | **GET** /v2/integrations/asana/{integration_id}/projects/{project_gid}/tasks | Get Asana Project Tasks
*IntegrationsApi* | [**getAsanaProjects**](docs/Api/IntegrationsApi.md#getasanaprojects) | **GET** /v2/integrations/asana/{integration_id}/projects | Get Asana Projects
*IntegrationsApi* | [**getAsanaUsers**](docs/Api/IntegrationsApi.md#getasanausers) | **GET** /v2/integrations/asana/{integration_id}/users | Get Asana Users
*IntegrationsApi* | [**getAsanaWorkspaces**](docs/Api/IntegrationsApi.md#getasanaworkspaces) | **GET** /v2/integrations/asana/ | Get Asana Workspaces
*IntegrationsApi* | [**getBranches**](docs/Api/IntegrationsApi.md#getbranches) | **GET** /v2/integrations/gitlab/branches | Get Branches
*IntegrationsApi* | [**getCalendars**](docs/Api/IntegrationsApi.md#getcalendars) | **GET** /v2/integrations/google/calendar | Get Calendars
*IntegrationsApi* | [**getClickupSpaces**](docs/Api/IntegrationsApi.md#getclickupspaces) | **GET** /v2/integrations/clickup/{integration_id}/spaces | Get Clickup Spaces
*IntegrationsApi* | [**getClickupWorkspaces**](docs/Api/IntegrationsApi.md#getclickupworkspaces) | **GET** /v2/integrations/clickup/ | Get Clickup Workspaces
*IntegrationsApi* | [**getConfluencePages**](docs/Api/IntegrationsApi.md#getconfluencepages) | **GET** /v2/integrations/atlassian/confluence/spaces/{space_key}/pages | Get Confluence Pages
*IntegrationsApi* | [**getConfluenceSpaces**](docs/Api/IntegrationsApi.md#getconfluencespaces) | **GET** /v2/integrations/atlassian/confluence/spaces | Get Confluence Spaces
*IntegrationsApi* | [**getDriveFolders**](docs/Api/IntegrationsApi.md#getdrivefolders) | **GET** /v2/integrations/google/drive_folders | Get Drive Folders
*IntegrationsApi* | [**getHubspotCustomChannelConnect**](docs/Api/IntegrationsApi.md#gethubspotcustomchannelconnect) | **GET** /v2/integrations/hubspot_custom_channel_connect | Get Hubspot Custom Channel Connect
*IntegrationsApi* | [**getIntegration**](docs/Api/IntegrationsApi.md#getintegration) | **GET** /v2/integrations/{slug}/{integration_id} | Get Integration
*IntegrationsApi* | [**getJiraAssignees**](docs/Api/IntegrationsApi.md#getjiraassignees) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/assignees | Get Jira Assignees
*IntegrationsApi* | [**getJiraIssues**](docs/Api/IntegrationsApi.md#getjiraissues) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/issues | Get Jira Issues
*IntegrationsApi* | [**getJiraProjects**](docs/Api/IntegrationsApi.md#getjiraprojects) | **GET** /v2/integrations/atlassian/jira/projects | Get Jira Projects
*IntegrationsApi* | [**getJiraTransitions**](docs/Api/IntegrationsApi.md#getjiratransitions) | **GET** /v2/integrations/atlassian/jira/issues/{issue_key}/transitions | Get Jira Transitions
*IntegrationsApi* | [**getMembers**](docs/Api/IntegrationsApi.md#getmembers) | **GET** /v2/integrations/wix/members | Get Members
*IntegrationsApi* | [**getPickerToken**](docs/Api/IntegrationsApi.md#getpickertoken) | **GET** /v2/integrations/google/picker_token | Get Picker Token
*IntegrationsApi* | [**getPowerbiWorkspaces**](docs/Api/IntegrationsApi.md#getpowerbiworkspaces) | **GET** /v2/integrations/powerbi/workspaces | Get Powerbi Workspaces
*IntegrationsApi* | [**getProfileInformation**](docs/Api/IntegrationsApi.md#getprofileinformation) | **GET** /v2/integrations/instagram/profile_information | Get Profile Information
*IntegrationsApi* | [**getProjects**](docs/Api/IntegrationsApi.md#getprojects) | **GET** /v2/integrations/gitlab/projects | Get Projects
*IntegrationsApi* | [**getRepos**](docs/Api/IntegrationsApi.md#getrepos) | **GET** /v2/integrations/github/repos | Get Repos
*IntegrationsApi* | [**getSheets**](docs/Api/IntegrationsApi.md#getsheets) | **GET** /v2/integrations/google/sheets/{document_id} | Get Sheets
*IntegrationsApi* | [**getShopify**](docs/Api/IntegrationsApi.md#getshopify) | **GET** /v2/integrations/shopify/ | Get Shopify
*IntegrationsApi* | [**getSlackChannels**](docs/Api/IntegrationsApi.md#getslackchannels) | **GET** /v2/integrations/slack/{slack_team_id}/channels | Get Slack Channels
*IntegrationsApi* | [**getSlackWorkspaces**](docs/Api/IntegrationsApi.md#getslackworkspaces) | **GET** /v2/integrations/slack/ | Get Slack Workspaces
*IntegrationsApi* | [**getWordpressPostCategories**](docs/Api/IntegrationsApi.md#getwordpresspostcategories) | **GET** /v2/integrations/wordpress/{integration_id}/categories | Get Wordpress Post Categories
*IntegrationsApi* | [**getWordpressPostTags**](docs/Api/IntegrationsApi.md#getwordpressposttags) | **GET** /v2/integrations/wordpress/{integration_id}/tags | Get Wordpress Post Tags
*IntegrationsApi* | [**getWordpressSites**](docs/Api/IntegrationsApi.md#getwordpresssites) | **GET** /v2/integrations/wordpress/sites | Get Wordpress Sites
*IntegrationsApi* | [**integrationAuthorize**](docs/Api/IntegrationsApi.md#integrationauthorize) | **GET** /v2/integrations/{slug}/authorize | Integration Authorize
*IntegrationsApi* | [**integrationCallback**](docs/Api/IntegrationsApi.md#integrationcallback) | **GET** /v2/integrations/{slug}/callback | Integration Callback
*IntegrationsApi* | [**listJiraWebhooks**](docs/Api/IntegrationsApi.md#listjirawebhooks) | **GET** /v2/integrations/atlassian/jira/webhooks | List Jira Webhooks
*IntegrationsApi* | [**listProductFruitsKbCategories**](docs/Api/IntegrationsApi.md#listproductfruitskbcategories) | **GET** /v2/integrations/product-fruits/kb/categories | List Product Fruits Kb Categories
*IntegrationsApi* | [**listProductFruitsKbLanguages**](docs/Api/IntegrationsApi.md#listproductfruitskblanguages) | **GET** /v2/integrations/product-fruits/kb/languages | List Product Fruits Kb Languages
*IntegrationsApi* | [**listZendeskKbCategories**](docs/Api/IntegrationsApi.md#listzendeskkbcategories) | **GET** /v2/integrations/zendesk/kb/categories | List Zendesk Kb Categories
*IntegrationsApi* | [**listZendeskKbLabels**](docs/Api/IntegrationsApi.md#listzendeskkblabels) | **GET** /v2/integrations/zendesk/kb/labels | List Zendesk Kb Labels
*IntegrationsApi* | [**listZendeskKbLocales**](docs/Api/IntegrationsApi.md#listzendeskkblocales) | **GET** /v2/integrations/zendesk/kb/locales | List Zendesk Kb Locales
*IntegrationsApi* | [**listZendeskKbSections**](docs/Api/IntegrationsApi.md#listzendeskkbsections) | **GET** /v2/integrations/zendesk/kb/sections | List Zendesk Kb Sections
*IntegrationsApi* | [**messagingWebhook**](docs/Api/IntegrationsApi.md#messagingwebhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook
*IntegrationsApi* | [**messagingWebhookHead**](docs/Api/IntegrationsApi.md#messagingwebhookhead) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head
*IntegrationsApi* | [**resolveIntegrationGatewayToken**](docs/Api/IntegrationsApi.md#resolveintegrationgatewaytoken) | **GET** /v2/integrations/integrate/gateway/{token} | Resolve an integration gateway token
*IntegrationsApi* | [**searchIntegrations**](docs/Api/IntegrationsApi.md#searchintegrations) | **POST** /v2/integrations/{slug} | Search Integrations
*IntegrationsApi* | [**shopRedact**](docs/Api/IntegrationsApi.md#shopredact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact
*IntegrationsApi* | [**updateAdminConsent**](docs/Api/IntegrationsApi.md#updateadminconsent) | **POST** /v2/integrations/microsoft_entra_id/admin_consent | Update Admin Consent
*IntegrationsApi* | [**updateAllowedDirectories**](docs/Api/IntegrationsApi.md#updatealloweddirectories) | **PUT** /v2/integrations/google/allowed_directories | Update Allowed Directories
*LogsApi* | [**searchLogs**](docs/Api/LogsApi.md#searchlogs) | **POST** /v2/logs/search | Search logs
*MCPConnectorsApi* | [**createMcpConnector**](docs/Api/MCPConnectorsApi.md#createmcpconnector) | **POST** /v2/mcp_connectors/create | Create Mcp Connector
*MCPConnectorsApi* | [**deleteMcpConnector**](docs/Api/MCPConnectorsApi.md#deletemcpconnector) | **DELETE** /v2/mcp_connectors/{connector_id} | Delete Mcp Connector
*MCPConnectorsApi* | [**getMcpConnector**](docs/Api/MCPConnectorsApi.md#getmcpconnector) | **GET** /v2/mcp_connectors/{connector_id} | Get Mcp Connector
*MCPConnectorsApi* | [**mcpConnectorOauthAuthorizationUrl**](docs/Api/MCPConnectorsApi.md#mcpconnectoroauthauthorizationurl) | **GET** /v2/mcp_connectors/oauth/requests/{request_id}/url | Mcp Connector Oauth Authorization Url
*MCPConnectorsApi* | [**searchMcpConnectors**](docs/Api/MCPConnectorsApi.md#searchmcpconnectors) | **POST** /v2/mcp_connectors/search | Search Mcp Connectors
*MCPConnectorsApi* | [**startMcpConnectorOauth**](docs/Api/MCPConnectorsApi.md#startmcpconnectoroauth) | **POST** /v2/mcp_connectors/{connector_id}/oauth/authorize | Start Mcp Connector Oauth
*MCPConnectorsApi* | [**testMcpConnector**](docs/Api/MCPConnectorsApi.md#testmcpconnector) | **POST** /v2/mcp_connectors/{connector_id}/test | Test Mcp Connector
*MCPConnectorsApi* | [**updateMcpConnector**](docs/Api/MCPConnectorsApi.md#updatemcpconnector) | **PUT** /v2/mcp_connectors/{connector_id} | Update Mcp Connector
*MCPServersApi* | [**bulkDeleteMcpServers**](docs/Api/MCPServersApi.md#bulkdeletemcpservers) | **POST** /v2/mcp_servers/delete | Bulk Delete Mcp Servers
*MCPServersApi* | [**createMcpServer**](docs/Api/MCPServersApi.md#createmcpserver) | **POST** /v2/mcp_servers/create | Create Mcp Server
*MCPServersApi* | [**deleteMcpServer**](docs/Api/MCPServersApi.md#deletemcpserver) | **DELETE** /v2/mcp_servers/{mcp_server_id} | Delete Mcp Server
*MCPServersApi* | [**getAllMcpSubservers**](docs/Api/MCPServersApi.md#getallmcpsubservers) | **GET** /v2/mcp_servers/all | Get All Mcp Subservers
*MCPServersApi* | [**getMcpServer**](docs/Api/MCPServersApi.md#getmcpserver) | **GET** /v2/mcp_servers/{mcp_server_id} | Get Mcp Server
*MCPServersApi* | [**searchMcpServers**](docs/Api/MCPServersApi.md#searchmcpservers) | **POST** /v2/mcp_servers/ | Search Mcp Servers
*MCPServersApi* | [**updateMcpServer**](docs/Api/MCPServersApi.md#updatemcpserver) | **PUT** /v2/mcp_servers/{mcp_server_id} | Update Mcp Server
*MeApi* | [**completeUserOnboarding**](docs/Api/MeApi.md#completeuseronboarding) | **PATCH** /v2/users/me/onboarding | Complete User Onboarding
*MeApi* | [**getUserOnboarding**](docs/Api/MeApi.md#getuseronboarding) | **GET** /v2/users/me/onboarding | Get User Onboarding
*MeApi* | [**recordAffiliateReferral**](docs/Api/MeApi.md#recordaffiliatereferral) | **POST** /v2/users/me/signup-source | Record Affiliate Referral
*MeApi* | [**reportClientError**](docs/Api/MeApi.md#reportclienterror) | **POST** /v2/users/me/client-errors | Report Client Error
*MeApi* | [**saveAistudioOnboardingSetup**](docs/Api/MeApi.md#saveaistudioonboardingsetup) | **PATCH** /v2/users/me/onboarding/aistudio-setup | Save Aistudio Onboarding Setup
*MeApi* | [**saveAmicitedOnboardingIntegrations**](docs/Api/MeApi.md#saveamicitedonboardingintegrations) | **PATCH** /v2/users/me/onboarding/amicited-integrations | Save Amicited Onboarding Integrations
*MeApi* | [**saveOnboardingProfile**](docs/Api/MeApi.md#saveonboardingprofile) | **PATCH** /v2/users/me/onboarding/profile | Save Onboarding Profile
*MediaApi* | [**getTranscript**](docs/Api/MediaApi.md#gettranscript) | **POST** /v2/media/transcript | Get Transcript
*MediaApi* | [**getTranscriptResult**](docs/Api/MediaApi.md#gettranscriptresult) | **POST** /v2/media/transcript_status | Get Transcript Result
*MediaApi* | [**getYoutubeTranscript**](docs/Api/MediaApi.md#getyoutubetranscript) | **POST** /v2/media/youtube/transcript | Get Youtube Transcript
*MemoryApi* | [**createNode**](docs/Api/MemoryApi.md#createnode) | **POST** /v2/memory/node/create | Create Node
*MemoryApi* | [**deleteNode**](docs/Api/MemoryApi.md#deletenode) | **DELETE** /v2/memory/node/{node_id} | Delete Node
*MemoryApi* | [**getNode**](docs/Api/MemoryApi.md#getnode) | **POST** /v2/memory/node/{node_id} | Get Node
*MemoryApi* | [**getOffloadedContent**](docs/Api/MemoryApi.md#getoffloadedcontent) | **POST** /v2/memory/node/{node_id}/offload/{offload_id} | Get Offloaded Content
*MemoryApi* | [**processDocuments**](docs/Api/MemoryApi.md#processdocuments) | **POST** /v2/memory/process-documents | Process Documents
*MemoryApi* | [**searchMemoryCategories**](docs/Api/MemoryApi.md#searchmemorycategories) | **POST** /v2/memory/search | Search Memory Categories
*MemoryApi* | [**searchMemoryNodeName**](docs/Api/MemoryApi.md#searchmemorynodename) | **POST** /v2/memory/search_node_name | Search Memory Node Name
*MemoryApi* | [**searchMemoryNodePath**](docs/Api/MemoryApi.md#searchmemorynodepath) | **POST** /v2/memory/search_node_path | Search Memory Node Path
*MemoryApi* | [**updateNode**](docs/Api/MemoryApi.md#updatenode) | **PUT** /v2/memory/node/{node_id} | Update Node
*MemoryApi* | [**uploadMemoryNodeDocument**](docs/Api/MemoryApi.md#uploadmemorynodedocument) | **POST** /v2/memory/upload/{cat_id} | Upload Memory Node Document
*MicrosoftOutlookApi* | [**updateAdminConsent**](docs/Api/MicrosoftOutlookApi.md#updateadminconsent) | **POST** /v2/integrations/microsoft_entra_id/admin_consent | Update Admin Consent
*NotificationSettingsApi* | [**getNotificationSettings**](docs/Api/NotificationSettingsApi.md#getnotificationsettings) | **GET** /v2/settings/notifications | Get Notification Settings
*NotificationSettingsApi* | [**listNotificationDeliveries**](docs/Api/NotificationSettingsApi.md#listnotificationdeliveries) | **GET** /v2/settings/notification/deliveries | List Notification Deliveries
*NotificationSettingsApi* | [**renderNotificationDelivery**](docs/Api/NotificationSettingsApi.md#rendernotificationdelivery) | **GET** /v2/settings/notification/deliveries/{delivery_id}/html | Render Notification Delivery
*NotificationSettingsApi* | [**updateNotificationSettings**](docs/Api/NotificationSettingsApi.md#updatenotificationsettings) | **PUT** /v2/settings/notifications | Update Notification Settings
*NotificationsApi* | [**cancelNotificationQueueForWorkspace**](docs/Api/NotificationsApi.md#cancelnotificationqueueforworkspace) | **DELETE** /v2/notifications/queue/workspaces/{target_workspace_id} | Cancel Notification Queue For Workspace
*NotificationsApi* | [**createSequenceStep**](docs/Api/NotificationsApi.md#createsequencestep) | **POST** /v2/notifications/marketing/sequence/steps | Create Sequence Step
*NotificationsApi* | [**deleteNotificationDelivery**](docs/Api/NotificationsApi.md#deletenotificationdelivery) | **DELETE** /v2/notifications/queue/history/{delivery_id} | Delete Notification Delivery
*NotificationsApi* | [**deleteSequenceStep**](docs/Api/NotificationsApi.md#deletesequencestep) | **DELETE** /v2/notifications/marketing/sequence/steps/{step_id} | Delete Sequence Step
*NotificationsApi* | [**getDigestTrophy**](docs/Api/NotificationsApi.md#getdigesttrophy) | **GET** /v2/public/notifications/digest-trophy.png | Get Digest Trophy
*NotificationsApi* | [**getMarketingAccess**](docs/Api/NotificationsApi.md#getmarketingaccess) | **GET** /v2/notifications/marketing/access | Get Marketing Access
*NotificationsApi* | [**listNotificationDeliveryHistory**](docs/Api/NotificationsApi.md#listnotificationdeliveryhistory) | **GET** /v2/notifications/queue/history | List Notification Delivery History
*NotificationsApi* | [**listNotificationDeliveryHistoryDaily**](docs/Api/NotificationsApi.md#listnotificationdeliveryhistorydaily) | **GET** /v2/notifications/queue/history/daily | List Notification Delivery History Daily
*NotificationsApi* | [**listNotificationQueueRecipients**](docs/Api/NotificationsApi.md#listnotificationqueuerecipients) | **GET** /v2/notifications/queue/workspaces/{target_workspace_id}/recipients | List Notification Queue Recipients
*NotificationsApi* | [**listSequenceSteps**](docs/Api/NotificationsApi.md#listsequencesteps) | **GET** /v2/notifications/marketing/sequence/steps | List Sequence Steps
*NotificationsApi* | [**previewNotificationEmail**](docs/Api/NotificationsApi.md#previewnotificationemail) | **POST** /v2/notifications/queue/preview | Preview Notification Email
*NotificationsApi* | [**renderCampaignDraft**](docs/Api/NotificationsApi.md#rendercampaigndraft) | **POST** /v2/notifications/marketing/render | Render Campaign Draft
*NotificationsApi* | [**renderNotificationDeliveryHistoryEmail**](docs/Api/NotificationsApi.md#rendernotificationdeliveryhistoryemail) | **GET** /v2/notifications/queue/history/{delivery_id}/email | Render Notification Delivery History Email
*NotificationsApi* | [**searchUsersForMarketing**](docs/Api/NotificationsApi.md#searchusersformarketing) | **GET** /v2/notifications/search/users | Search Users For Marketing
*NotificationsApi* | [**searchWorkspacesForMarketing**](docs/Api/NotificationsApi.md#searchworkspacesformarketing) | **GET** /v2/notifications/search/workspaces | Search Workspaces For Marketing
*NotificationsApi* | [**sendMarketingTestEmail**](docs/Api/NotificationsApi.md#sendmarketingtestemail) | **POST** /v2/notifications/marketing/send-test | Send Marketing Test Email
*NotificationsApi* | [**summarizeNotificationQueue**](docs/Api/NotificationsApi.md#summarizenotificationqueue) | **GET** /v2/notifications/queue/workspaces | Summarize Notification Queue
*NotificationsApi* | [**updateSequenceStep**](docs/Api/NotificationsApi.md#updatesequencestep) | **PUT** /v2/notifications/marketing/sequence/steps/{step_id} | Update Sequence Step
*ObservabilityDriverApi* | [**activateLangfuseObservabilityDriver**](docs/Api/ObservabilityDriverApi.md#activatelangfuseobservabilitydriver) | **POST** /v2/observability_driver/langfuse | Activate Langfuse Observability Driver
*ObservabilityDriverApi* | [**deleteObservabilityDriver**](docs/Api/ObservabilityDriverApi.md#deleteobservabilitydriver) | **DELETE** /v2/observability_driver/{driver_type} | Delete Observability Driver
*ObservabilityDriverApi* | [**getObservabilityDriver**](docs/Api/ObservabilityDriverApi.md#getobservabilitydriver) | **GET** /v2/observability_driver/{driver_type} | Get Observability Driver
*ObservabilityDriverApi* | [**getObservabilityDriverWorkspace**](docs/Api/ObservabilityDriverApi.md#getobservabilitydriverworkspace) | **POST** /v2/observability_driver/ | Get Observability Driver Workspace
*ObservabilityDriverApi* | [**updateLangfuseObservabilityDriver**](docs/Api/ObservabilityDriverApi.md#updatelangfuseobservabilitydriver) | **PUT** /v2/observability_driver/langfuse | Update Langfuse Observability Driver
*PhotoAIApi* | [**explore**](docs/Api/PhotoAIApi.md#explore) | **GET** /v2/photo_ai/public/explore | Explore
*PhotoAIApi* | [**getEffects**](docs/Api/PhotoAIApi.md#geteffects) | **GET** /v2/photo_ai/public/effects | Get Effects
*PhotoAIApi* | [**getModels**](docs/Api/PhotoAIApi.md#getmodels) | **GET** /v2/photo_ai/public/models | Get Models
*PhotoAIApi* | [**getStyles**](docs/Api/PhotoAIApi.md#getstyles) | **GET** /v2/photo_ai/public/styles | Get Styles
*PhotoAIApi* | [**getTemplates**](docs/Api/PhotoAIApi.md#gettemplates) | **GET** /v2/photo_ai/public/templates | Get Templates
*PowerBIApi* | [**getPowerbiWorkspaces**](docs/Api/PowerBIApi.md#getpowerbiworkspaces) | **GET** /v2/integrations/powerbi/workspaces | Get Powerbi Workspaces
*ProductFruitsApi* | [**listProductFruitsKbCategories**](docs/Api/ProductFruitsApi.md#listproductfruitskbcategories) | **GET** /v2/integrations/product-fruits/kb/categories | List Product Fruits Kb Categories
*ProductFruitsApi* | [**listProductFruitsKbLanguages**](docs/Api/ProductFruitsApi.md#listproductfruitskblanguages) | **GET** /v2/integrations/product-fruits/kb/languages | List Product Fruits Kb Languages
*ProjectInboxApi* | [**archive**](docs/Api/ProjectInboxApi.md#archive) | **POST** /v2/projects/{project_id}/inbox/{entry_id}/archive | Archive
*ProjectInboxApi* | [**deleteEntry**](docs/Api/ProjectInboxApi.md#deleteentry) | **DELETE** /v2/projects/{project_id}/inbox/{entry_id} | Delete Entry
*ProjectInboxApi* | [**getEntry**](docs/Api/ProjectInboxApi.md#getentry) | **GET** /v2/projects/{project_id}/inbox/{entry_id} | Get Entry
*ProjectInboxApi* | [**markAllRead**](docs/Api/ProjectInboxApi.md#markallread) | **POST** /v2/projects/{project_id}/inbox/mark-all-read | Mark All Read
*ProjectInboxApi* | [**markRead**](docs/Api/ProjectInboxApi.md#markread) | **POST** /v2/projects/{project_id}/inbox/{entry_id}/read | Mark Read
*ProjectInboxApi* | [**searchProjectInbox**](docs/Api/ProjectInboxApi.md#searchprojectinbox) | **POST** /v2/projects/{project_id}/inbox/ | Search Project Inbox
*ProjectInboxApi* | [**unreadCount**](docs/Api/ProjectInboxApi.md#unreadcount) | **GET** /v2/projects/{project_id}/inbox/unread-count | Unread Count
*ProjectIssueTagsApi* | [**createProjectIssueTag**](docs/Api/ProjectIssueTagsApi.md#createprojectissuetag) | **POST** /v2/projects/{project_id}/tags/create | Create Project Issue Tag
*ProjectIssueTagsApi* | [**deleteProjectIssueTag**](docs/Api/ProjectIssueTagsApi.md#deleteprojectissuetag) | **DELETE** /v2/projects/{project_id}/tags/{tag_id} | Delete Project Issue Tag
*ProjectIssueTagsApi* | [**getProjectIssueTag**](docs/Api/ProjectIssueTagsApi.md#getprojectissuetag) | **GET** /v2/projects/{project_id}/tags/{tag_id} | Get Project Issue Tag
*ProjectIssueTagsApi* | [**searchProjectIssueTags**](docs/Api/ProjectIssueTagsApi.md#searchprojectissuetags) | **POST** /v2/projects/{project_id}/tags/ | Search Project Issue Tags
*ProjectIssueTagsApi* | [**updateProjectIssueTag**](docs/Api/ProjectIssueTagsApi.md#updateprojectissuetag) | **PUT** /v2/projects/{project_id}/tags/{tag_id} | Update Project Issue Tag
*ProjectIssuesApi* | [**addUserComment**](docs/Api/ProjectIssuesApi.md#addusercomment) | **POST** /v2/projects/{project_id}/issues/{issue_id}/comments | Add User Comment
*ProjectIssuesApi* | [**cancelAllIssues**](docs/Api/ProjectIssuesApi.md#cancelallissues) | **POST** /v2/projects/{project_id}/issues/cancel-all | Cancel All Issues
*ProjectIssuesApi* | [**cancelIssue**](docs/Api/ProjectIssuesApi.md#cancelissue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/cancel | Cancel Issue
*ProjectIssuesApi* | [**createProjectIssue**](docs/Api/ProjectIssuesApi.md#createprojectissue) | **POST** /v2/projects/{project_id}/issues/create | Create Project Issue
*ProjectIssuesApi* | [**deleteIssue**](docs/Api/ProjectIssuesApi.md#deleteissue) | **DELETE** /v2/projects/{project_id}/issues/{issue_id} | Delete Issue
*ProjectIssuesApi* | [**deleteIssuesByStatus**](docs/Api/ProjectIssuesApi.md#deleteissuesbystatus) | **DELETE** /v2/projects/{project_id}/issues/by-status/{status} | Delete Issues By Status
*ProjectIssuesApi* | [**dispatchIssue**](docs/Api/ProjectIssuesApi.md#dispatchissue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/dispatch | Dispatch Issue
*ProjectIssuesApi* | [**getProjectIssue**](docs/Api/ProjectIssuesApi.md#getprojectissue) | **GET** /v2/projects/{project_id}/issues/{issue_id} | Get Project Issue
*ProjectIssuesApi* | [**reopenIssuesByStatus**](docs/Api/ProjectIssuesApi.md#reopenissuesbystatus) | **POST** /v2/projects/{project_id}/issues/by-status/{status}/reopen | Reopen Issues By Status
*ProjectIssuesApi* | [**searchProjectIssues**](docs/Api/ProjectIssuesApi.md#searchprojectissues) | **POST** /v2/projects/{project_id}/issues/ | Search Project Issues
*ProjectIssuesApi* | [**updateProjectIssue**](docs/Api/ProjectIssuesApi.md#updateprojectissue) | **PUT** /v2/projects/{project_id}/issues/{issue_id} | Update Project Issue
*ProjectIssuesApi* | [**uploadArtefact**](docs/Api/ProjectIssuesApi.md#uploadartefact) | **POST** /v2/projects/{project_id}/issues/{issue_id}/artefacts | Upload Artefact
*PromptsApi* | [**createPrompt**](docs/Api/PromptsApi.md#createprompt) | **POST** /v2/prompts/create | Create Prompt
*PromptsApi* | [**createPromptCategory**](docs/Api/PromptsApi.md#createpromptcategory) | **POST** /v2/prompts/categories/create | Create Prompt Category
*PromptsApi* | [**deletePrompt**](docs/Api/PromptsApi.md#deleteprompt) | **DELETE** /v2/prompts/{prompt_id} | Delete Prompt
*PromptsApi* | [**deletePromptCategory**](docs/Api/PromptsApi.md#deletepromptcategory) | **DELETE** /v2/prompts/categories/{cat_id} | Delete Prompt Category
*PromptsApi* | [**optimizePrompt**](docs/Api/PromptsApi.md#optimizeprompt) | **POST** /v2/prompts/optimize | Optimize Prompt
*PromptsApi* | [**searchPromptCategories**](docs/Api/PromptsApi.md#searchpromptcategories) | **POST** /v2/prompts/categories/search | Search Prompt Categories
*PromptsApi* | [**searchPrompts**](docs/Api/PromptsApi.md#searchprompts) | **POST** /v2/prompts/search | Search Prompts
*PromptsApi* | [**updatePrompt**](docs/Api/PromptsApi.md#updateprompt) | **PUT** /v2/prompts/{prompt_id} | Update Prompt
*PromptsApi* | [**updatePromptCategory**](docs/Api/PromptsApi.md#updatepromptcategory) | **PUT** /v2/prompts/categories/{cat_id} | Update Prompt Category
*RunnersApi* | [**deleteRunner**](docs/Api/RunnersApi.md#deleterunner) | **DELETE** /v2/runners/{runner_id} | Delete Runner
*RunnersApi* | [**listRunners**](docs/Api/RunnersApi.md#listrunners) | **GET** /v2/runners/ | List Runners
*RunnersApi* | [**registerRunner**](docs/Api/RunnersApi.md#registerrunner) | **POST** /v2/runners/register | Register Runner
*RunnersApi* | [**runnerActivityEvent**](docs/Api/RunnersApi.md#runneractivityevent) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/event | Runner Activity Event
*RunnersApi* | [**runnerClaim**](docs/Api/RunnersApi.md#runnerclaim) | **POST** /v2/runners/{runner_id}/claim | Runner Claim
*RunnersApi* | [**runnerHeartbeat**](docs/Api/RunnersApi.md#runnerheartbeat) | **POST** /v2/runners/{runner_id}/heartbeat | Runner Heartbeat
*RunnersApi* | [**runnerLog**](docs/Api/RunnersApi.md#runnerlog) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/log | Runner Log
*RunnersApi* | [**runnerResult**](docs/Api/RunnersApi.md#runnerresult) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/result | Runner Result
*SERPApi* | [**serpSearch**](docs/Api/SERPApi.md#serpsearch) | **POST** /v2/serp/serp/search | Serp Search
*SERPApi* | [**serpVolumes**](docs/Api/SERPApi.md#serpvolumes) | **POST** /v2/serp/serp/volumes | Serp Volumes
*SERPApi* | [**serpVolumesPingback**](docs/Api/SERPApi.md#serpvolumespingback) | **GET** /v2/serp/serp/volumes/pingback/{token}/{id}/{tag} | Serp Volumes Pingback
*SchedulesApi* | [**bulkDeleteSchedules**](docs/Api/SchedulesApi.md#bulkdeleteschedules) | **POST** /v2/schedules/delete | Bulk Delete Schedules
*SchedulesApi* | [**bulkRunSchedules**](docs/Api/SchedulesApi.md#bulkrunschedules) | **POST** /v2/schedules/run | Bulk Run Schedules
*SchedulesApi* | [**bulkUpdateSchedules**](docs/Api/SchedulesApi.md#bulkupdateschedules) | **PUT** /v2/schedules/update | Bulk Update Schedules
*SchedulesApi* | [**createSchedules**](docs/Api/SchedulesApi.md#createschedules) | **POST** /v2/schedules/create | Create Schedules
*SchedulesApi* | [**deleteSchedule**](docs/Api/SchedulesApi.md#deleteschedule) | **DELETE** /v2/schedules/{schedule_id} | Delete Schedule
*SchedulesApi* | [**deleteScheduleUrl**](docs/Api/SchedulesApi.md#deletescheduleurl) | **DELETE** /v2/schedules/{schedule_id}/urls/{domain_id}/{url_id} | Delete Schedule Url
*SchedulesApi* | [**getSchedule**](docs/Api/SchedulesApi.md#getschedule) | **GET** /v2/schedules/{schedule_id} | Get Schedule
*SchedulesApi* | [**getScheduleUrlDetails**](docs/Api/SchedulesApi.md#getscheduleurldetails) | **GET** /v2/schedules/{schedule_id}/urls/{domain_id}/{url_id} | Get Schedule Url Details
*SchedulesApi* | [**getSchedules**](docs/Api/SchedulesApi.md#getschedules) | **POST** /v2/schedules/ | Get Schedules
*SchedulesApi* | [**runSchedule**](docs/Api/SchedulesApi.md#runschedule) | **POST** /v2/schedules/run/{schedule_id} | Run Schedule
*SchedulesApi* | [**searchScheduleUrls**](docs/Api/SchedulesApi.md#searchscheduleurls) | **POST** /v2/schedules/urls/ | Search Schedule Urls
*SchedulesApi* | [**updateSchedule**](docs/Api/SchedulesApi.md#updateschedule) | **PUT** /v2/schedules/{schedule_id} | Update Schedule
*SemanticSearchApi* | [**getSimilarDocsByDocId**](docs/Api/SemanticSearchApi.md#getsimilardocsbydocid) | **POST** /v2/similarities/document/live | Get Similar Docs By Doc Id
*SemanticSearchApi* | [**getSimilarDocsByQuery**](docs/Api/SemanticSearchApi.md#getsimilardocsbyquery) | **POST** /v2/similarities/query/live | Get Similar Docs By Query
*SemanticSearchApi* | [**scheduleSimilarDocsByDocId**](docs/Api/SemanticSearchApi.md#schedulesimilardocsbydocid) | **POST** /v2/similarities/document | Schedule Similar Docs By Doc Id
*SemanticSearchApi* | [**scheduleSimilarDocsByQuery**](docs/Api/SemanticSearchApi.md#schedulesimilardocsbyquery) | **POST** /v2/similarities/query | Schedule Similar Docs By Query
*ShopifyApi* | [**contentUpdated**](docs/Api/ShopifyApi.md#contentupdated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated
*ShopifyApi* | [**customerDataRequest**](docs/Api/ShopifyApi.md#customerdatarequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request
*ShopifyApi* | [**customerRedact**](docs/Api/ShopifyApi.md#customerredact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact
*ShopifyApi* | [**getShopify**](docs/Api/ShopifyApi.md#getshopify) | **GET** /v2/integrations/shopify/ | Get Shopify
*ShopifyApi* | [**shopRedact**](docs/Api/ShopifyApi.md#shopredact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact
*SlackApi* | [**getSlackChannels**](docs/Api/SlackApi.md#getslackchannels) | **GET** /v2/integrations/slack/{slack_team_id}/channels | Get Slack Channels
*SlackApi* | [**getSlackWorkspaces**](docs/Api/SlackApi.md#getslackworkspaces) | **GET** /v2/integrations/slack/ | Get Slack Workspaces
*TagsApi* | [**createTag**](docs/Api/TagsApi.md#createtag) | **POST** /v2/tags/create | Create Tag
*TagsApi* | [**deleteTag**](docs/Api/TagsApi.md#deletetag) | **DELETE** /v2/tags/{tag_id} | Delete Tag
*TagsApi* | [**searchTags**](docs/Api/TagsApi.md#searchtags) | **POST** /v2/tags/search | Search Tags
*TagsApi* | [**updateTag**](docs/Api/TagsApi.md#updatetag) | **PUT** /v2/tags/{tag_id} | Update Tag
*V3Api* | [**cancelFlowSessionV3**](docs/Api/V3Api.md#cancelflowsessionv3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3
*V3Api* | [**createChatbotSessionV3**](docs/Api/V3Api.md#createchatbotsessionv3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3
*V3Api* | [**createFlowSessionV3**](docs/Api/V3Api.md#createflowsessionv3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3
*V3Api* | [**createMessageFeedbackV3**](docs/Api/V3Api.md#createmessagefeedbackv3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3
*V3Api* | [**createV3FlowAssistantSession**](docs/Api/V3Api.md#createv3flowassistantsession) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session
*V3Api* | [**deleteAttachmentV3**](docs/Api/V3Api.md#deleteattachmentv3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3
*V3Api* | [**fireChatHookV3**](docs/Api/V3Api.md#firechathookv3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3
*V3Api* | [**fireSessionClosed**](docs/Api/V3Api.md#firesessionclosed) | **POST** /v3/flows/{flow_id}/sessions/{session_id}/fire-session-closed | Fire Session Closed
*V3Api* | [**getAllComponentsV3**](docs/Api/V3Api.md#getallcomponentsv3) | **GET** /v3/flows/components/all | Get All Components V3
*V3Api* | [**getArtefactContentV3**](docs/Api/V3Api.md#getartefactcontentv3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content
*V3Api* | [**getAttachmentsV3**](docs/Api/V3Api.md#getattachmentsv3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3
*V3Api* | [**getTool**](docs/Api/V3Api.md#gettool) | **GET** /v3/tools/{step_name} | Get Tool
*V3Api* | [**getV3Components**](docs/Api/V3Api.md#getv3components) | **GET** /v3/flows/components/v3 | Get V3 Components
*V3Api* | [**goBackV3**](docs/Api/V3Api.md#gobackv3) | **POST** /v3/flows/sessions/back | Go Back V3
*V3Api* | [**invokeFlowResponseV3**](docs/Api/V3Api.md#invokeflowresponsev3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3
*V3Api* | [**invokeSearchV3**](docs/Api/V3Api.md#invokesearchv3) | **POST** /v3/flows/sessions/search | Invoke Search V3
*V3Api* | [**invokeV3FlowAssistantResponse**](docs/Api/V3Api.md#invokev3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response
*V3Api* | [**listTools**](docs/Api/V3Api.md#listtools) | **GET** /v3/tools | List Tools
*V3Api* | [**pollFlowResponseV3**](docs/Api/V3Api.md#pollflowresponsev3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3
*V3Api* | [**pollUiElementAssistant**](docs/Api/V3Api.md#polluielementassistant) | **POST** /v3/flow-assistants/ui-element/{session_id}/events/{from_timestamp} | Poll Ui Element Assistant
*V3Api* | [**pollV3FlowAssistantResponse**](docs/Api/V3Api.md#pollv3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response
*V3Api* | [**resumeHookV3**](docs/Api/V3Api.md#resumehookv3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3
*V3Api* | [**startUiElementAssistant**](docs/Api/V3Api.md#startuielementassistant) | **POST** /v3/flow-assistants/ui-element | Start Ui Element Assistant
*V3Api* | [**updateSessionVariablesV3**](docs/Api/V3Api.md#updatesessionvariablesv3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3
*V3Api* | [**uploadAttachmentsV3**](docs/Api/V3Api.md#uploadattachmentsv3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3
*V3Api* | [**validateComponent**](docs/Api/V3Api.md#validatecomponent) | **POST** /v3/flows/components/{component_id}/validate | Validate Component
*V3Api* | [**validateFlow**](docs/Api/V3Api.md#validateflow) | **POST** /v3/flows/validate | Validate Flow
*WebAuthApi* | [**getUser**](docs/Api/WebAuthApi.md#getuser) | **GET** /v2/auth/me | Get User
*WellKnownApi* | [**aistudioProtectedResourceMetadata**](docs/Api/WellKnownApi.md#aistudioprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/aistudio | Aistudio Protected Resource Metadata
*WellKnownApi* | [**amicitedProtectedResourceMetadata**](docs/Api/WellKnownApi.md#amicitedprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited/{workspace_id} | Amicited Protected Resource Metadata
*WellKnownApi* | [**amicitedSharedProtectedResourceMetadata**](docs/Api/WellKnownApi.md#amicitedsharedprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited | Amicited Shared Protected Resource Metadata
*WellKnownApi* | [**marketingProtectedResourceMetadata**](docs/Api/WellKnownApi.md#marketingprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/marketing | Marketing Protected Resource Metadata
*WellKnownApi* | [**oauthAuthorizationServerMetadata**](docs/Api/WellKnownApi.md#oauthauthorizationservermetadata) | **GET** /.well-known/oauth-authorization-server | Oauth Authorization Server Metadata
*WellKnownApi* | [**openaiAppsChallenge**](docs/Api/WellKnownApi.md#openaiappschallenge) | **GET** /.well-known/openai-apps-challenge | Openai Apps Challenge
*WellKnownApi* | [**openidConfiguration**](docs/Api/WellKnownApi.md#openidconfiguration) | **GET** /.well-known/openid-configuration | Openid Configuration
*WixApi* | [**getMembers**](docs/Api/WixApi.md#getmembers) | **GET** /v2/integrations/wix/members | Get Members
*WordPressApi* | [**getWordpressPostCategories**](docs/Api/WordPressApi.md#getwordpresspostcategories) | **GET** /v2/integrations/wordpress/{integration_id}/categories | Get Wordpress Post Categories
*WordPressApi* | [**getWordpressPostTags**](docs/Api/WordPressApi.md#getwordpressposttags) | **GET** /v2/integrations/wordpress/{integration_id}/tags | Get Wordpress Post Tags
*WordPressApi* | [**getWordpressSites**](docs/Api/WordPressApi.md#getwordpresssites) | **GET** /v2/integrations/wordpress/sites | Get Wordpress Sites
*WorkspaceModelsApi* | [**bulkDeleteWorkspaceModels**](docs/Api/WorkspaceModelsApi.md#bulkdeleteworkspacemodels) | **POST** /v2/workspace_models/delete | Bulk Delete Workspace Models
*WorkspaceModelsApi* | [**createWorkspaceModel**](docs/Api/WorkspaceModelsApi.md#createworkspacemodel) | **POST** /v2/workspace_models/create | Create Workspace Model
*WorkspaceModelsApi* | [**deleteWorkspaceModel**](docs/Api/WorkspaceModelsApi.md#deleteworkspacemodel) | **DELETE** /v2/workspace_models/{workspace_model_id} | Delete Workspace Model
*WorkspaceModelsApi* | [**getAvailableModels**](docs/Api/WorkspaceModelsApi.md#getavailablemodels) | **GET** /v2/workspace_models/available | Get Available Models
*WorkspaceModelsApi* | [**searchWorkspaceModels**](docs/Api/WorkspaceModelsApi.md#searchworkspacemodels) | **POST** /v2/workspace_models/search | Search Workspace Models
*WorkspaceModelsApi* | [**setDefaultWorkspaceModel**](docs/Api/WorkspaceModelsApi.md#setdefaultworkspacemodel) | **POST** /v2/workspace_models/{workspace_model_id}/set-default | Set Default Workspace Model
*WorkspaceModelsApi* | [**updateWorkspaceModel**](docs/Api/WorkspaceModelsApi.md#updateworkspacemodel) | **PUT** /v2/workspace_models/{workspace_model_id} | Update Workspace Model
*WorkspacesApi* | [**acceptInvitation**](docs/Api/WorkspacesApi.md#acceptinvitation) | **POST** /v2/workspaces/me/invitations/{invitation_id}/accept | Accept Invitation
*WorkspacesApi* | [**addWorkspaceUser**](docs/Api/WorkspacesApi.md#addworkspaceuser) | **POST** /v2/workspaces/{workspace_id}/add-member | Add Workspace User
*WorkspacesApi* | [**cancelWorkspaceInvitation**](docs/Api/WorkspacesApi.md#cancelworkspaceinvitation) | **DELETE** /v2/workspaces/{workspace_id}/invitations/{invitation_id} | Cancel Workspace Invitation
*WorkspacesApi* | [**createWorkspace**](docs/Api/WorkspacesApi.md#createworkspace) | **POST** /v2/workspaces/create | Create Workspace
*WorkspacesApi* | [**declineInvitation**](docs/Api/WorkspacesApi.md#declineinvitation) | **POST** /v2/workspaces/me/invitations/{invitation_id}/decline | Decline Invitation
*WorkspacesApi* | [**deleteWorkspace**](docs/Api/WorkspacesApi.md#deleteworkspace) | **DELETE** /v2/workspaces/{workspace_id} | Delete Workspace
*WorkspacesApi* | [**deleteWorkspaceUser**](docs/Api/WorkspacesApi.md#deleteworkspaceuser) | **DELETE** /v2/workspaces/{workspace_id}/{user_id} | Delete Workspace User
*WorkspacesApi* | [**getMyInvitations**](docs/Api/WorkspacesApi.md#getmyinvitations) | **GET** /v2/workspaces/me/invitations | Get My Invitations
*WorkspacesApi* | [**getWorkspace**](docs/Api/WorkspacesApi.md#getworkspace) | **POST** /v2/workspaces/{workspace_id} | Get Workspace
*WorkspacesApi* | [**getWorkspaceInvitations**](docs/Api/WorkspacesApi.md#getworkspaceinvitations) | **GET** /v2/workspaces/{workspace_id}/invitations | Get Workspace Invitations
*WorkspacesApi* | [**searchMyWorkspaces**](docs/Api/WorkspacesApi.md#searchmyworkspaces) | **POST** /v2/workspaces/me/my_workspaces | Search My Workspaces
*WorkspacesApi* | [**searchWorkspaceUsers**](docs/Api/WorkspacesApi.md#searchworkspaceusers) | **POST** /v2/workspaces/{workspace_id}/users | Search Workspace Users
*WorkspacesApi* | [**transferWorkspaceOwnership**](docs/Api/WorkspacesApi.md#transferworkspaceownership) | **POST** /v2/workspaces/{workspace_id}/transfer-ownership/{new_owner_user_id} | Transfer Workspace Ownership
*WorkspacesApi* | [**updateWorkspace**](docs/Api/WorkspacesApi.md#updateworkspace) | **PUT** /v2/workspaces/{workspace_id} | Update Workspace
*WorkspacesApi* | [**updateWorkspaceCreditAlertThreshold**](docs/Api/WorkspacesApi.md#updateworkspacecreditalertthreshold) | **PUT** /v2/workspaces/{workspace_id}/credit-alert-threshold | Update Workspace Credit Alert Threshold
*WorkspacesApi* | [**updateWorkspaceCreditLimit**](docs/Api/WorkspacesApi.md#updateworkspacecreditlimit) | **PUT** /v2/workspaces/{workspace_id}/credit-limit | Update Workspace Credit Limit
*WorkspacesApi* | [**updateWorkspaceUser**](docs/Api/WorkspacesApi.md#updateworkspaceuser) | **PUT** /v2/workspaces/{workspace_id}/{user_id} | Update Workspace User
*ZendeskApi* | [**listZendeskKbCategories**](docs/Api/ZendeskApi.md#listzendeskkbcategories) | **GET** /v2/integrations/zendesk/kb/categories | List Zendesk Kb Categories
*ZendeskApi* | [**listZendeskKbLabels**](docs/Api/ZendeskApi.md#listzendeskkblabels) | **GET** /v2/integrations/zendesk/kb/labels | List Zendesk Kb Labels
*ZendeskApi* | [**listZendeskKbLocales**](docs/Api/ZendeskApi.md#listzendeskkblocales) | **GET** /v2/integrations/zendesk/kb/locales | List Zendesk Kb Locales
*ZendeskApi* | [**listZendeskKbSections**](docs/Api/ZendeskApi.md#listzendeskkbsections) | **GET** /v2/integrations/zendesk/kb/sections | List Zendesk Kb Sections
*ZendeskChannelApi* | [**messagingWebhook**](docs/Api/ZendeskChannelApi.md#messagingwebhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook
*ZendeskChannelApi* | [**messagingWebhookHead**](docs/Api/ZendeskChannelApi.md#messagingwebhookhead) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head

## Models

- [A11yCheckResultSchema](docs/Model/A11yCheckResultSchema.md)
- [A11yReviewListResponse](docs/Model/A11yReviewListResponse.md)
- [A11yReviewReportResponse](docs/Model/A11yReviewReportResponse.md)
- [A11yReviewScheduleResponse](docs/Model/A11yReviewScheduleResponse.md)
- [AIProjectTemplateCardResponse](docs/Model/AIProjectTemplateCardResponse.md)
- [AIProjectTemplateDetailResponse](docs/Model/AIProjectTemplateDetailResponse.md)
- [AIStudioFlowTemplateResponse](docs/Model/AIStudioFlowTemplateResponse.md)
- [AIStudioMCPClientConnection](docs/Model/AIStudioMCPClientConnection.md)
- [AIStudioMCPConnectionResponse](docs/Model/AIStudioMCPConnectionResponse.md)
- [AIStudioMCPConnectionsResponse](docs/Model/AIStudioMCPConnectionsResponse.md)
- [AIStudioMCPToolSummary](docs/Model/AIStudioMCPToolSummary.md)
- [AIStudioOnboardingIntegration](docs/Model/AIStudioOnboardingIntegration.md)
- [AIStudioOnboardingSetupRequest](docs/Model/AIStudioOnboardingSetupRequest.md)
- [AIStudioSystemPromptGenerateRequest](docs/Model/AIStudioSystemPromptGenerateRequest.md)
- [AIStudioSystemPromptResponse](docs/Model/AIStudioSystemPromptResponse.md)
- [AbcClass](docs/Model/AbcClass.md)
- [AcquisitionChannel](docs/Model/AcquisitionChannel.md)
- [AdDeliveryMetricsResponse](docs/Model/AdDeliveryMetricsResponse.md)
- [AdPlatform](docs/Model/AdPlatform.md)
- [AddressListRequest](docs/Model/AddressListRequest.md)
- [AdsSemanticGroupEntry](docs/Model/AdsSemanticGroupEntry.md)
- [AdsSemanticMapResponse](docs/Model/AdsSemanticMapResponse.md)
- [AdsSemanticPoint](docs/Model/AdsSemanticPoint.md)
- [AdsSemanticPointType](docs/Model/AdsSemanticPointType.md)
- [AdsetEfficiencyItemResponse](docs/Model/AdsetEfficiencyItemResponse.md)
- [AdsetEfficiencyResponse](docs/Model/AdsetEfficiencyResponse.md)
- [AffiliateReferralRequest](docs/Model/AffiliateReferralRequest.md)
- [AgentGridBulkDeleteResponse](docs/Model/AgentGridBulkDeleteResponse.md)
- [AgentGridBulkInsertResponse](docs/Model/AgentGridBulkInsertResponse.md)
- [AgentGridCreateRequest](docs/Model/AgentGridCreateRequest.md)
- [AgentGridExportCsvRequest](docs/Model/AgentGridExportCsvRequest.md)
- [AgentGridExportCsvRequestFiltersValue](docs/Model/AgentGridExportCsvRequestFiltersValue.md)
- [AgentGridFieldRequest](docs/Model/AgentGridFieldRequest.md)
- [AgentGridFieldResponse](docs/Model/AgentGridFieldResponse.md)
- [AgentGridFieldType](docs/Model/AgentGridFieldType.md)
- [AgentGridImportError](docs/Model/AgentGridImportError.md)
- [AgentGridImportStartResponse](docs/Model/AgentGridImportStartResponse.md)
- [AgentGridImportStatusResponse](docs/Model/AgentGridImportStatusResponse.md)
- [AgentGridResponse](docs/Model/AgentGridResponse.md)
- [AgentGridRowInsertRequest](docs/Model/AgentGridRowInsertRequest.md)
- [AgentGridRowInsertResponse](docs/Model/AgentGridRowInsertResponse.md)
- [AgentGridRowUpdateRequest](docs/Model/AgentGridRowUpdateRequest.md)
- [AgentGridRowsBulkDeleteRequest](docs/Model/AgentGridRowsBulkDeleteRequest.md)
- [AgentGridRowsBulkInsertRequest](docs/Model/AgentGridRowsBulkInsertRequest.md)
- [AgentGridSearchListRequest](docs/Model/AgentGridSearchListRequest.md)
- [AgentGridSearchRequest](docs/Model/AgentGridSearchRequest.md)
- [AgentGridSearchResponse](docs/Model/AgentGridSearchResponse.md)
- [AgentGridUpdateRequest](docs/Model/AgentGridUpdateRequest.md)
- [AgentPromptCandidate](docs/Model/AgentPromptCandidate.md)
- [AgentTeamProjectChatRequest](docs/Model/AgentTeamProjectChatRequest.md)
- [AgentTeamProjectCreate](docs/Model/AgentTeamProjectCreate.md)
- [AgentTeamProjectResponse](docs/Model/AgentTeamProjectResponse.md)
- [AgentTeamProjectSearchRequest](docs/Model/AgentTeamProjectSearchRequest.md)
- [AgentTeamProjectUpdate](docs/Model/AgentTeamProjectUpdate.md)
- [AiShareOfVoiceOverviewResponse](docs/Model/AiShareOfVoiceOverviewResponse.md)
- [AirtableBaseResponse](docs/Model/AirtableBaseResponse.md)
- [AirtableBasesResponse](docs/Model/AirtableBasesResponse.md)
- [AirtableFieldResponse](docs/Model/AirtableFieldResponse.md)
- [AirtableTableResponse](docs/Model/AirtableTableResponse.md)
- [AirtableTablesResponse](docs/Model/AirtableTablesResponse.md)
- [AirtableViewResponse](docs/Model/AirtableViewResponse.md)
- [AllFlowsSearchRequest](docs/Model/AllFlowsSearchRequest.md)
- [AlternateToBadTargetSchema](docs/Model/AlternateToBadTargetSchema.md)
- [AmICitedAcquisitionPageRowResponse](docs/Model/AmICitedAcquisitionPageRowResponse.md)
- [AmICitedAcquisitionQueryRowResponse](docs/Model/AmICitedAcquisitionQueryRowResponse.md)
- [AmICitedAdDeliveryPoint](docs/Model/AmICitedAdDeliveryPoint.md)
- [AmICitedAdEfficiencyPoint](docs/Model/AmICitedAdEfficiencyPoint.md)
- [AmICitedAdImpactVerdict](docs/Model/AmICitedAdImpactVerdict.md)
- [AmICitedAdIntensityPeriod](docs/Model/AmICitedAdIntensityPeriod.md)
- [AmICitedAdPeriodPerformance](docs/Model/AmICitedAdPeriodPerformance.md)
- [AmICitedAdPlatformCost](docs/Model/AmICitedAdPlatformCost.md)
- [AmICitedAdsCorrelationDiagnostic](docs/Model/AmICitedAdsCorrelationDiagnostic.md)
- [AmICitedAdsCorrelations](docs/Model/AmICitedAdsCorrelations.md)
- [AmICitedAdsRadarAd](docs/Model/AmICitedAdsRadarAd.md)
- [AmICitedAdsRadarAdPrompt](docs/Model/AmICitedAdsRadarAdPrompt.md)
- [AmICitedAdsRadarAdvertiser](docs/Model/AmICitedAdsRadarAdvertiser.md)
- [AmICitedAdsRadarAdvertiserDay](docs/Model/AmICitedAdsRadarAdvertiserDay.md)
- [AmICitedAdsRadarDay](docs/Model/AmICitedAdsRadarDay.md)
- [AmICitedAdsRadarResponse](docs/Model/AmICitedAdsRadarResponse.md)
- [AmICitedAdsRadarTotals](docs/Model/AmICitedAdsRadarTotals.md)
- [AmICitedAgentRunQuotaResponse](docs/Model/AmICitedAgentRunQuotaResponse.md)
- [AmICitedAiKeywordVolumeRequest](docs/Model/AmICitedAiKeywordVolumeRequest.md)
- [AmICitedAiKeywordVolumeResponse](docs/Model/AmICitedAiKeywordVolumeResponse.md)
- [AmICitedAiKeywordVolumesResponse](docs/Model/AmICitedAiKeywordVolumesResponse.md)
- [AmICitedAiMonthlySearchResponse](docs/Model/AmICitedAiMonthlySearchResponse.md)
- [AmICitedAlertChannels](docs/Model/AmICitedAlertChannels.md)
- [AmICitedAlertSettings](docs/Model/AmICitedAlertSettings.md)
- [AmICitedAnswerFeatureElement](docs/Model/AmICitedAnswerFeatureElement.md)
- [AmICitedAnswerFeatureTable](docs/Model/AmICitedAnswerFeatureTable.md)
- [AmICitedAnswerFeatures](docs/Model/AmICitedAnswerFeatures.md)
- [AmICitedArticleGenerateRequest](docs/Model/AmICitedArticleGenerateRequest.md)
- [AmICitedArticleListResponse](docs/Model/AmICitedArticleListResponse.md)
- [AmICitedArticlePostType](docs/Model/AmICitedArticlePostType.md)
- [AmICitedArticlePromptItem](docs/Model/AmICitedArticlePromptItem.md)
- [AmICitedArticlePromptsResponse](docs/Model/AmICitedArticlePromptsResponse.md)
- [AmICitedArticlePublicShareRequest](docs/Model/AmICitedArticlePublicShareRequest.md)
- [AmICitedArticleResponse](docs/Model/AmICitedArticleResponse.md)
- [AmICitedArticleUpdateRequest](docs/Model/AmICitedArticleUpdateRequest.md)
- [AmICitedAttributionQa](docs/Model/AmICitedAttributionQa.md)
- [AmICitedAttributionQaCheck](docs/Model/AmICitedAttributionQaCheck.md)
- [AmICitedAttributionRowResponse](docs/Model/AmICitedAttributionRowResponse.md)
- [AmICitedAuthorityBandsResponse](docs/Model/AmICitedAuthorityBandsResponse.md)
- [AmICitedAuthorityCorrelationCellResponse](docs/Model/AmICitedAuthorityCorrelationCellResponse.md)
- [AmICitedAuthorityCorrelationDateRangeResponse](docs/Model/AmICitedAuthorityCorrelationDateRangeResponse.md)
- [AmICitedAuthorityCorrelationPairResponse](docs/Model/AmICitedAuthorityCorrelationPairResponse.md)
- [AmICitedAuthorityCorrelationResponse](docs/Model/AmICitedAuthorityCorrelationResponse.md)
- [AmICitedAuthorityCoverageResponse](docs/Model/AmICitedAuthorityCoverageResponse.md)
- [AmICitedAuthorityDateRangeResponse](docs/Model/AmICitedAuthorityDateRangeResponse.md)
- [AmICitedAuthorityHistoryPointResponse](docs/Model/AmICitedAuthorityHistoryPointResponse.md)
- [AmICitedAuthorityHostProviderPositionsResponse](docs/Model/AmICitedAuthorityHostProviderPositionsResponse.md)
- [AmICitedAuthorityHostResponse](docs/Model/AmICitedAuthorityHostResponse.md)
- [AmICitedAuthorityPositionResponse](docs/Model/AmICitedAuthorityPositionResponse.md)
- [AmICitedAuthorityPositionsResponse](docs/Model/AmICitedAuthorityPositionsResponse.md)
- [AmICitedAuthorityResponse](docs/Model/AmICitedAuthorityResponse.md)
- [AmICitedAuthorityRowResponse](docs/Model/AmICitedAuthorityRowResponse.md)
- [AmICitedAvailablePlatformResourceResponse](docs/Model/AmICitedAvailablePlatformResourceResponse.md)
- [AmICitedAvailablePlatformResourcesResponse](docs/Model/AmICitedAvailablePlatformResourcesResponse.md)
- [AmICitedBlendedAcquisition](docs/Model/AmICitedBlendedAcquisition.md)
- [AmICitedBrandOverrideCreateRequest](docs/Model/AmICitedBrandOverrideCreateRequest.md)
- [AmICitedBrandOverrideListResponse](docs/Model/AmICitedBrandOverrideListResponse.md)
- [AmICitedBrandOverrideResponse](docs/Model/AmICitedBrandOverrideResponse.md)
- [AmICitedBrandVisibilityRunRequest](docs/Model/AmICitedBrandVisibilityRunRequest.md)
- [AmICitedBrandVisibilityRunResponse](docs/Model/AmICitedBrandVisibilityRunResponse.md)
- [AmICitedCacRoasChannelRollup](docs/Model/AmICitedCacRoasChannelRollup.md)
- [AmICitedCacRoasRow](docs/Model/AmICitedCacRoasRow.md)
- [AmICitedCampaignDiagnosticsResponse](docs/Model/AmICitedCampaignDiagnosticsResponse.md)
- [AmICitedCampaignPerformance](docs/Model/AmICitedCampaignPerformance.md)
- [AmICitedCampaignPerformanceRowResponse](docs/Model/AmICitedCampaignPerformanceRowResponse.md)
- [AmICitedCampaignSpendShare](docs/Model/AmICitedCampaignSpendShare.md)
- [AmICitedChannelGa4Bucket](docs/Model/AmICitedChannelGa4Bucket.md)
- [AmICitedChannelLiftAssociation](docs/Model/AmICitedChannelLiftAssociation.md)
- [AmICitedChannelPerformance](docs/Model/AmICitedChannelPerformance.md)
- [AmICitedChannelSpendBucket](docs/Model/AmICitedChannelSpendBucket.md)
- [AmICitedCitationGapDateRangeResponse](docs/Model/AmICitedCitationGapDateRangeResponse.md)
- [AmICitedCitationsTimeseriesResponse](docs/Model/AmICitedCitationsTimeseriesResponse.md)
- [AmICitedCitationsTimeseriesRow](docs/Model/AmICitedCitationsTimeseriesRow.md)
- [AmICitedCitedHostsResponse](docs/Model/AmICitedCitedHostsResponse.md)
- [AmICitedCitedPageChange](docs/Model/AmICitedCitedPageChange.md)
- [AmICitedCitedPageChangesResponse](docs/Model/AmICitedCitedPageChangesResponse.md)
- [AmICitedCitedPageSignalChange](docs/Model/AmICitedCitedPageSignalChange.md)
- [AmICitedClarityOverviewResponse](docs/Model/AmICitedClarityOverviewResponse.md)
- [AmICitedClarityPageTrendResponse](docs/Model/AmICitedClarityPageTrendResponse.md)
- [AmICitedClarityPagesResponse](docs/Model/AmICitedClarityPagesResponse.md)
- [AmICitedClickWaterfallResponse](docs/Model/AmICitedClickWaterfallResponse.md)
- [AmICitedCmsSource](docs/Model/AmICitedCmsSource.md)
- [AmICitedComparisonAmICitedAdDeliveryPoint](docs/Model/AmICitedComparisonAmICitedAdDeliveryPoint.md)
- [AmICitedComparisonAmICitedAdEfficiencyPoint](docs/Model/AmICitedComparisonAmICitedAdEfficiencyPoint.md)
- [AmICitedComparisonAmICitedAdPeriodPerformance](docs/Model/AmICitedComparisonAmICitedAdPeriodPerformance.md)
- [AmICitedComparisonAmICitedCampaignPerformance](docs/Model/AmICitedComparisonAmICitedCampaignPerformance.md)
- [AmICitedComparisonAmICitedCampaignSpendShare](docs/Model/AmICitedComparisonAmICitedCampaignSpendShare.md)
- [AmICitedComparisonAmICitedHourlyAdsOrders](docs/Model/AmICitedComparisonAmICitedHourlyAdsOrders.md)
- [AmICitedComparisonAmICitedSpendBucketEffectiveness](docs/Model/AmICitedComparisonAmICitedSpendBucketEffectiveness.md)
- [AmICitedComparisonAmICitedSpendReconciliation](docs/Model/AmICitedComparisonAmICitedSpendReconciliation.md)
- [AmICitedComparisonAmICitedWeekdayEffectiveness](docs/Model/AmICitedComparisonAmICitedWeekdayEffectiveness.md)
- [AmICitedComparisonDictStrUnionIntFloatNoneType](docs/Model/AmICitedComparisonDictStrUnionIntFloatNoneType.md)
- [AmICitedComparisonDictStrUnionIntFloatNoneTypeCurrentValue](docs/Model/AmICitedComparisonDictStrUnionIntFloatNoneTypeCurrentValue.md)
- [AmICitedCompetitorBulkCreateRequest](docs/Model/AmICitedCompetitorBulkCreateRequest.md)
- [AmICitedCompetitorCandidate](docs/Model/AmICitedCompetitorCandidate.md)
- [AmICitedCompetitorCandidatePrompt](docs/Model/AmICitedCompetitorCandidatePrompt.md)
- [AmICitedCompetitorCandidatesResponse](docs/Model/AmICitedCompetitorCandidatesResponse.md)
- [AmICitedCompetitorCitationResponse](docs/Model/AmICitedCompetitorCitationResponse.md)
- [AmICitedCompetitorCreateRequest](docs/Model/AmICitedCompetitorCreateRequest.md)
- [AmICitedCompetitorEntry](docs/Model/AmICitedCompetitorEntry.md)
- [AmICitedCompetitorListResponse](docs/Model/AmICitedCompetitorListResponse.md)
- [AmICitedCompetitorProduct](docs/Model/AmICitedCompetitorProduct.md)
- [AmICitedCompetitorResponse](docs/Model/AmICitedCompetitorResponse.md)
- [AmICitedCompetitorSourcesResponse](docs/Model/AmICitedCompetitorSourcesResponse.md)
- [AmICitedCompetitorStructureResponse](docs/Model/AmICitedCompetitorStructureResponse.md)
- [AmICitedCompetitorUpdateRequest](docs/Model/AmICitedCompetitorUpdateRequest.md)
- [AmICitedCompetitorVelocityResponse](docs/Model/AmICitedCompetitorVelocityResponse.md)
- [AmICitedCompetitorVocabularyResponse](docs/Model/AmICitedCompetitorVocabularyResponse.md)
- [AmICitedConcentrationPoint](docs/Model/AmICitedConcentrationPoint.md)
- [AmICitedContentChangeAgeBandResponse](docs/Model/AmICitedContentChangeAgeBandResponse.md)
- [AmICitedContentChangeCohortResponse](docs/Model/AmICitedContentChangeCohortResponse.md)
- [AmICitedContentChangeDateRangeResponse](docs/Model/AmICitedContentChangeDateRangeResponse.md)
- [AmICitedContentChangeDirectoryResponse](docs/Model/AmICitedContentChangeDirectoryResponse.md)
- [AmICitedContentChangeImpactPointResponse](docs/Model/AmICitedContentChangeImpactPointResponse.md)
- [AmICitedContentChangeImpactResponse](docs/Model/AmICitedContentChangeImpactResponse.md)
- [AmICitedContentChangeKeywordDayResponse](docs/Model/AmICitedContentChangeKeywordDayResponse.md)
- [AmICitedContentChangeKeywordResponse](docs/Model/AmICitedContentChangeKeywordResponse.md)
- [AmICitedContentChangeKeywordsResponse](docs/Model/AmICitedContentChangeKeywordsResponse.md)
- [AmICitedContentChangeMonthlyImpactResponse](docs/Model/AmICitedContentChangeMonthlyImpactResponse.md)
- [AmICitedContentChangeRowResponse](docs/Model/AmICitedContentChangeRowResponse.md)
- [AmICitedContentChangeScorecardResponse](docs/Model/AmICitedContentChangeScorecardResponse.md)
- [AmICitedContentChangeTimelineDayResponse](docs/Model/AmICitedContentChangeTimelineDayResponse.md)
- [AmICitedContentChangeWeekResponse](docs/Model/AmICitedContentChangeWeekResponse.md)
- [AmICitedContentChangesResponse](docs/Model/AmICitedContentChangesResponse.md)
- [AmICitedContentKeywordPagePairResponse](docs/Model/AmICitedContentKeywordPagePairResponse.md)
- [AmICitedContentKeywordPagePairsDateRangeResponse](docs/Model/AmICitedContentKeywordPagePairsDateRangeResponse.md)
- [AmICitedContentKeywordPagePairsResponse](docs/Model/AmICitedContentKeywordPagePairsResponse.md)
- [AmICitedContributionLadder](docs/Model/AmICitedContributionLadder.md)
- [AmICitedContributionStep](docs/Model/AmICitedContributionStep.md)
- [AmICitedConversionLocationRowResponse](docs/Model/AmICitedConversionLocationRowResponse.md)
- [AmICitedCostComparison](docs/Model/AmICitedCostComparison.md)
- [AmICitedCoverageState](docs/Model/AmICitedCoverageState.md)
- [AmICitedCreditSpendResponse](docs/Model/AmICitedCreditSpendResponse.md)
- [AmICitedCtrGapBandResponse](docs/Model/AmICitedCtrGapBandResponse.md)
- [AmICitedCtrGapCurvePointResponse](docs/Model/AmICitedCtrGapCurvePointResponse.md)
- [AmICitedCtrGapCurveResponse](docs/Model/AmICitedCtrGapCurveResponse.md)
- [AmICitedCtrGapDateRangeResponse](docs/Model/AmICitedCtrGapDateRangeResponse.md)
- [AmICitedCtrGapResponse](docs/Model/AmICitedCtrGapResponse.md)
- [AmICitedCtrGapRowResponse](docs/Model/AmICitedCtrGapRowResponse.md)
- [AmICitedCtrGapSegmentResponse](docs/Model/AmICitedCtrGapSegmentResponse.md)
- [AmICitedDailyCostMix](docs/Model/AmICitedDailyCostMix.md)
- [AmICitedDashboardArea](docs/Model/AmICitedDashboardArea.md)
- [AmICitedDashboardEvent](docs/Model/AmICitedDashboardEvent.md)
- [AmICitedDashboardKpis](docs/Model/AmICitedDashboardKpis.md)
- [AmICitedDashboardMetricsResponse](docs/Model/AmICitedDashboardMetricsResponse.md)
- [AmICitedDataChatRequest](docs/Model/AmICitedDataChatRequest.md)
- [AmICitedDataChatSessionResponse](docs/Model/AmICitedDataChatSessionResponse.md)
- [AmICitedDataHealthRecheckRequest](docs/Model/AmICitedDataHealthRecheckRequest.md)
- [AmICitedDataHealthRecheckResponse](docs/Model/AmICitedDataHealthRecheckResponse.md)
- [AmICitedDecayConfidenceResponse](docs/Model/AmICitedDecayConfidenceResponse.md)
- [AmICitedDecayCurveResponse](docs/Model/AmICitedDecayCurveResponse.md)
- [AmICitedDecayPeriodResponse](docs/Model/AmICitedDecayPeriodResponse.md)
- [AmICitedDecayRankPointResponse](docs/Model/AmICitedDecayRankPointResponse.md)
- [AmICitedDecayResponse](docs/Model/AmICitedDecayResponse.md)
- [AmICitedDecayRowResponse](docs/Model/AmICitedDecayRowResponse.md)
- [AmICitedDecaySplitResponse](docs/Model/AmICitedDecaySplitResponse.md)
- [AmICitedDecayTotalsResponse](docs/Model/AmICitedDecayTotalsResponse.md)
- [AmICitedDirectoryDateRangeResponse](docs/Model/AmICitedDirectoryDateRangeResponse.md)
- [AmICitedDirectoryMoneyResponse](docs/Model/AmICitedDirectoryMoneyResponse.md)
- [AmICitedDirectoryNodeResponse](docs/Model/AmICitedDirectoryNodeResponse.md)
- [AmICitedDirectoryTreeResponse](docs/Model/AmICitedDirectoryTreeResponse.md)
- [AmICitedDomainCreateRequest](docs/Model/AmICitedDomainCreateRequest.md)
- [AmICitedDomainResponse](docs/Model/AmICitedDomainResponse.md)
- [AmICitedDomainUpdateRequest](docs/Model/AmICitedDomainUpdateRequest.md)
- [AmICitedDowntime](docs/Model/AmICitedDowntime.md)
- [AmICitedDowntimeDay](docs/Model/AmICitedDowntimeDay.md)
- [AmICitedDowntimePlatformSpend](docs/Model/AmICitedDowntimePlatformSpend.md)
- [AmICitedDowntimeWindow](docs/Model/AmICitedDowntimeWindow.md)
- [AmICitedEshopAnchorProduct](docs/Model/AmICitedEshopAnchorProduct.md)
- [AmICitedEshopAssortmentResponse](docs/Model/AmICitedEshopAssortmentResponse.md)
- [AmICitedEshopAttachRatePair](docs/Model/AmICitedEshopAttachRatePair.md)
- [AmICitedEshopBasketSizeBand](docs/Model/AmICitedEshopBasketSizeBand.md)
- [AmICitedEshopBundlePreview](docs/Model/AmICitedEshopBundlePreview.md)
- [AmICitedEshopBuyerType](docs/Model/AmICitedEshopBuyerType.md)
- [AmICitedEshopBuyerUnitEconomics](docs/Model/AmICitedEshopBuyerUnitEconomics.md)
- [AmICitedEshopCacRoasResponse](docs/Model/AmICitedEshopCacRoasResponse.md)
- [AmICitedEshopCalendarHoliday](docs/Model/AmICitedEshopCalendarHoliday.md)
- [AmICitedEshopCalendarResponse](docs/Model/AmICitedEshopCalendarResponse.md)
- [AmICitedEshopCalendarSlot](docs/Model/AmICitedEshopCalendarSlot.md)
- [AmICitedEshopCarrier](docs/Model/AmICitedEshopCarrier.md)
- [AmICitedEshopCarrierReturn](docs/Model/AmICitedEshopCarrierReturn.md)
- [AmICitedEshopCockpitResponse](docs/Model/AmICitedEshopCockpitResponse.md)
- [AmICitedEshopCohortCell](docs/Model/AmICitedEshopCohortCell.md)
- [AmICitedEshopCohortPayback](docs/Model/AmICitedEshopCohortPayback.md)
- [AmICitedEshopConsistencyCheck](docs/Model/AmICitedEshopConsistencyCheck.md)
- [AmICitedEshopCostCoveragePreview](docs/Model/AmICitedEshopCostCoveragePreview.md)
- [AmICitedEshopCostInputsResponse](docs/Model/AmICitedEshopCostInputsResponse.md)
- [AmICitedEshopCostInputsUpsertRequest](docs/Model/AmICitedEshopCostInputsUpsertRequest.md)
- [AmICitedEshopCostMixResponse](docs/Model/AmICitedEshopCostMixResponse.md)
- [AmICitedEshopCostPeriod](docs/Model/AmICitedEshopCostPeriod.md)
- [AmICitedEshopCoverageDay](docs/Model/AmICitedEshopCoverageDay.md)
- [AmICitedEshopCrossSourceResponse](docs/Model/AmICitedEshopCrossSourceResponse.md)
- [AmICitedEshopCurrency](docs/Model/AmICitedEshopCurrency.md)
- [AmICitedEshopCurrencyRatePointResponse](docs/Model/AmICitedEshopCurrencyRatePointResponse.md)
- [AmICitedEshopCurrencyResponse](docs/Model/AmICitedEshopCurrencyResponse.md)
- [AmICitedEshopCustomCostResponse](docs/Model/AmICitedEshopCustomCostResponse.md)
- [AmICitedEshopCustomCostUpsertRequest](docs/Model/AmICitedEshopCustomCostUpsertRequest.md)
- [AmICitedEshopCustomerCadence](docs/Model/AmICitedEshopCustomerCadence.md)
- [AmICitedEshopCustomerDay](docs/Model/AmICitedEshopCustomerDay.md)
- [AmICitedEshopCustomerDetailResponse](docs/Model/AmICitedEshopCustomerDetailResponse.md)
- [AmICitedEshopCustomerHabit](docs/Model/AmICitedEshopCustomerHabit.md)
- [AmICitedEshopCustomerIdentity](docs/Model/AmICitedEshopCustomerIdentity.md)
- [AmICitedEshopCustomerIdentityRequest](docs/Model/AmICitedEshopCustomerIdentityRequest.md)
- [AmICitedEshopCustomerOrder](docs/Model/AmICitedEshopCustomerOrder.md)
- [AmICitedEshopCustomerPreview](docs/Model/AmICitedEshopCustomerPreview.md)
- [AmICitedEshopCustomerProduct](docs/Model/AmICitedEshopCustomerProduct.md)
- [AmICitedEshopCustomerRanking](docs/Model/AmICitedEshopCustomerRanking.md)
- [AmICitedEshopDataAssertion](docs/Model/AmICitedEshopDataAssertion.md)
- [AmICitedEshopEntryFunnel](docs/Model/AmICitedEshopEntryFunnel.md)
- [AmICitedEshopEntryProductCohort](docs/Model/AmICitedEshopEntryProductCohort.md)
- [AmICitedEshopEntryProductPreview](docs/Model/AmICitedEshopEntryProductPreview.md)
- [AmICitedEshopEntryProductResponse](docs/Model/AmICitedEshopEntryProductResponse.md)
- [AmICitedEshopExpenseSource](docs/Model/AmICitedEshopExpenseSource.md)
- [AmICitedEshopExpenseSourceMonth](docs/Model/AmICitedEshopExpenseSourceMonth.md)
- [AmICitedEshopFactCoverage](docs/Model/AmICitedEshopFactCoverage.md)
- [AmICitedEshopGeoProfitLine](docs/Model/AmICitedEshopGeoProfitLine.md)
- [AmICitedEshopGeoProfitabilityResponse](docs/Model/AmICitedEshopGeoProfitabilityResponse.md)
- [AmICitedEshopGeographyConfidence](docs/Model/AmICitedEshopGeographyConfidence.md)
- [AmICitedEshopGeographyResponse](docs/Model/AmICitedEshopGeographyResponse.md)
- [AmICitedEshopHeatmapCell](docs/Model/AmICitedEshopHeatmapCell.md)
- [AmICitedEshopHourPreview](docs/Model/AmICitedEshopHourPreview.md)
- [AmICitedEshopKpiDeckResponse](docs/Model/AmICitedEshopKpiDeckResponse.md)
- [AmICitedEshopKpiValuesResponse](docs/Model/AmICitedEshopKpiValuesResponse.md)
- [AmICitedEshopLedgerResponse](docs/Model/AmICitedEshopLedgerResponse.md)
- [AmICitedEshopLedgerRow](docs/Model/AmICitedEshopLedgerRow.md)
- [AmICitedEshopLifecycleProxy](docs/Model/AmICitedEshopLifecycleProxy.md)
- [AmICitedEshopLifecycleSummary](docs/Model/AmICitedEshopLifecycleSummary.md)
- [AmICitedEshopLtvBand](docs/Model/AmICitedEshopLtvBand.md)
- [AmICitedEshopLtvByOrders](docs/Model/AmICitedEshopLtvByOrders.md)
- [AmICitedEshopLtvCohort](docs/Model/AmICitedEshopLtvCohort.md)
- [AmICitedEshopLtvCurvePoint](docs/Model/AmICitedEshopLtvCurvePoint.md)
- [AmICitedEshopLtvCut](docs/Model/AmICitedEshopLtvCut.md)
- [AmICitedEshopLtvLifespan](docs/Model/AmICitedEshopLtvLifespan.md)
- [AmICitedEshopLtvProjection](docs/Model/AmICitedEshopLtvProjection.md)
- [AmICitedEshopLtvResponse](docs/Model/AmICitedEshopLtvResponse.md)
- [AmICitedEshopMarginAlert](docs/Model/AmICitedEshopMarginAlert.md)
- [AmICitedEshopMarket](docs/Model/AmICitedEshopMarket.md)
- [AmICitedEshopMarketPreview](docs/Model/AmICitedEshopMarketPreview.md)
- [AmICitedEshopMarketingAdsResponse](docs/Model/AmICitedEshopMarketingAdsResponse.md)
- [AmICitedEshopMaturationResponse](docs/Model/AmICitedEshopMaturationResponse.md)
- [AmICitedEshopMaturationSummary](docs/Model/AmICitedEshopMaturationSummary.md)
- [AmICitedEshopMaturedDay](docs/Model/AmICitedEshopMaturedDay.md)
- [AmICitedEshopMetricGroupResponse](docs/Model/AmICitedEshopMetricGroupResponse.md)
- [AmICitedEshopMetricLibraryResponse](docs/Model/AmICitedEshopMetricLibraryResponse.md)
- [AmICitedEshopMetricResponse](docs/Model/AmICitedEshopMetricResponse.md)
- [AmICitedEshopMissingCostProduct](docs/Model/AmICitedEshopMissingCostProduct.md)
- [AmICitedEshopNamedCount](docs/Model/AmICitedEshopNamedCount.md)
- [AmICitedEshopNextAction](docs/Model/AmICitedEshopNextAction.md)
- [AmICitedEshopNextOrderGap](docs/Model/AmICitedEshopNextOrderGap.md)
- [AmICitedEshopNextProduct](docs/Model/AmICitedEshopNextProduct.md)
- [AmICitedEshopOperationsResponse](docs/Model/AmICitedEshopOperationsResponse.md)
- [AmICitedEshopOrderMixResponse](docs/Model/AmICitedEshopOrderMixResponse.md)
- [AmICitedEshopOrderSequence](docs/Model/AmICitedEshopOrderSequence.md)
- [AmICitedEshopOrderStatus](docs/Model/AmICitedEshopOrderStatus.md)
- [AmICitedEshopOrderTransitionTime](docs/Model/AmICitedEshopOrderTransitionTime.md)
- [AmICitedEshopOverviewResponse](docs/Model/AmICitedEshopOverviewResponse.md)
- [AmICitedEshopPageEconomics](docs/Model/AmICitedEshopPageEconomics.md)
- [AmICitedEshopPageEconomicsResponse](docs/Model/AmICitedEshopPageEconomicsResponse.md)
- [AmICitedEshopPaidEligibility](docs/Model/AmICitedEshopPaidEligibility.md)
- [AmICitedEshopPaidOrganicPreview](docs/Model/AmICitedEshopPaidOrganicPreview.md)
- [AmICitedEshopPaybackPoint](docs/Model/AmICitedEshopPaybackPoint.md)
- [AmICitedEshopPaymentMapEntry](docs/Model/AmICitedEshopPaymentMapEntry.md)
- [AmICitedEshopPaymentMapResponse](docs/Model/AmICitedEshopPaymentMapResponse.md)
- [AmICitedEshopPaymentMapUpsertRequest](docs/Model/AmICitedEshopPaymentMapUpsertRequest.md)
- [AmICitedEshopPaymentMethod](docs/Model/AmICitedEshopPaymentMethod.md)
- [AmICitedEshopPreviewsResponse](docs/Model/AmICitedEshopPreviewsResponse.md)
- [AmICitedEshopPriceBand](docs/Model/AmICitedEshopPriceBand.md)
- [AmICitedEshopPriceDispersion](docs/Model/AmICitedEshopPriceDispersion.md)
- [AmICitedEshopPriceDispersionCard](docs/Model/AmICitedEshopPriceDispersionCard.md)
- [AmICitedEshopPriceElasticity](docs/Model/AmICitedEshopPriceElasticity.md)
- [AmICitedEshopPriceStep](docs/Model/AmICitedEshopPriceStep.md)
- [AmICitedEshopPriceStudy](docs/Model/AmICitedEshopPriceStudy.md)
- [AmICitedEshopProduct](docs/Model/AmICitedEshopProduct.md)
- [AmICitedEshopProductAffinityResponse](docs/Model/AmICitedEshopProductAffinityResponse.md)
- [AmICitedEshopProductBundleResponse](docs/Model/AmICitedEshopProductBundleResponse.md)
- [AmICitedEshopProductBuyerLifetime](docs/Model/AmICitedEshopProductBuyerLifetime.md)
- [AmICitedEshopProductContribution](docs/Model/AmICitedEshopProductContribution.md)
- [AmICitedEshopProductCostBatchRequest](docs/Model/AmICitedEshopProductCostBatchRequest.md)
- [AmICitedEshopProductCostBatchResponse](docs/Model/AmICitedEshopProductCostBatchResponse.md)
- [AmICitedEshopProductCostImportResponse](docs/Model/AmICitedEshopProductCostImportResponse.md)
- [AmICitedEshopProductCostInForceResponse](docs/Model/AmICitedEshopProductCostInForceResponse.md)
- [AmICitedEshopProductCostResponse](docs/Model/AmICitedEshopProductCostResponse.md)
- [AmICitedEshopProductCostSetRequest](docs/Model/AmICitedEshopProductCostSetRequest.md)
- [AmICitedEshopProductCostUpsertRequest](docs/Model/AmICitedEshopProductCostUpsertRequest.md)
- [AmICitedEshopProductCostsPageResponse](docs/Model/AmICitedEshopProductCostsPageResponse.md)
- [AmICitedEshopProductDay](docs/Model/AmICitedEshopProductDay.md)
- [AmICitedEshopProductDetailResponse](docs/Model/AmICitedEshopProductDetailResponse.md)
- [AmICitedEshopProductFactCoverage](docs/Model/AmICitedEshopProductFactCoverage.md)
- [AmICitedEshopProductIdentity](docs/Model/AmICitedEshopProductIdentity.md)
- [AmICitedEshopProductItemset](docs/Model/AmICitedEshopProductItemset.md)
- [AmICitedEshopProductPartner](docs/Model/AmICitedEshopProductPartner.md)
- [AmICitedEshopProductPricePointResponse](docs/Model/AmICitedEshopProductPricePointResponse.md)
- [AmICitedEshopProductPriceSeriesResponse](docs/Model/AmICitedEshopProductPriceSeriesResponse.md)
- [AmICitedEshopProductRepeat](docs/Model/AmICitedEshopProductRepeat.md)
- [AmICitedEshopProductTrendItem](docs/Model/AmICitedEshopProductTrendItem.md)
- [AmICitedEshopProductTrendSummary](docs/Model/AmICitedEshopProductTrendSummary.md)
- [AmICitedEshopProductsResponse](docs/Model/AmICitedEshopProductsResponse.md)
- [AmICitedEshopProfitDriver](docs/Model/AmICitedEshopProfitDriver.md)
- [AmICitedEshopProfitPlanComparison](docs/Model/AmICitedEshopProfitPlanComparison.md)
- [AmICitedEshopProfitPlanResponse](docs/Model/AmICitedEshopProfitPlanResponse.md)
- [AmICitedEshopProfitPlanUpsertRequest](docs/Model/AmICitedEshopProfitPlanUpsertRequest.md)
- [AmICitedEshopProfitWindow](docs/Model/AmICitedEshopProfitWindow.md)
- [AmICitedEshopPromotion](docs/Model/AmICitedEshopPromotion.md)
- [AmICitedEshopPromotionsReport](docs/Model/AmICitedEshopPromotionsReport.md)
- [AmICitedEshopPurchaseFrequencyBucket](docs/Model/AmICitedEshopPurchaseFrequencyBucket.md)
- [AmICitedEshopReconciliationChannelResponse](docs/Model/AmICitedEshopReconciliationChannelResponse.md)
- [AmICitedEshopReconciliationCurrencyResponse](docs/Model/AmICitedEshopReconciliationCurrencyResponse.md)
- [AmICitedEshopReconciliationResponse](docs/Model/AmICitedEshopReconciliationResponse.md)
- [AmICitedEshopRefillBucket](docs/Model/AmICitedEshopRefillBucket.md)
- [AmICitedEshopRefillCohortTiming](docs/Model/AmICitedEshopRefillCohortTiming.md)
- [AmICitedEshopRefillWindow](docs/Model/AmICitedEshopRefillWindow.md)
- [AmICitedEshopRefundProxyMonth](docs/Model/AmICitedEshopRefundProxyMonth.md)
- [AmICitedEshopRepeatResponse](docs/Model/AmICitedEshopRepeatResponse.md)
- [AmICitedEshopReplenishmentCandidate](docs/Model/AmICitedEshopReplenishmentCandidate.md)
- [AmICitedEshopReplenishmentGapPreview](docs/Model/AmICitedEshopReplenishmentGapPreview.md)
- [AmICitedEshopReplenishmentResponse](docs/Model/AmICitedEshopReplenishmentResponse.md)
- [AmICitedEshopRetentionResponse](docs/Model/AmICitedEshopRetentionResponse.md)
- [AmICitedEshopSameItemRepeat](docs/Model/AmICitedEshopSameItemRepeat.md)
- [AmICitedEshopSegmentBaseline](docs/Model/AmICitedEshopSegmentBaseline.md)
- [AmICitedEshopSegmentCustomer](docs/Model/AmICitedEshopSegmentCustomer.md)
- [AmICitedEshopSegmentCustomersResponse](docs/Model/AmICitedEshopSegmentCustomersResponse.md)
- [AmICitedEshopSegmentDefinitionCustomersResponse](docs/Model/AmICitedEshopSegmentDefinitionCustomersResponse.md)
- [AmICitedEshopSegmentDefinitionListResponse](docs/Model/AmICitedEshopSegmentDefinitionListResponse.md)
- [AmICitedEshopSegmentDefinitionMatch](docs/Model/AmICitedEshopSegmentDefinitionMatch.md)
- [AmICitedEshopSegmentDefinitionResponse](docs/Model/AmICitedEshopSegmentDefinitionResponse.md)
- [AmICitedEshopSegmentDefinitionUpsertRequest](docs/Model/AmICitedEshopSegmentDefinitionUpsertRequest.md)
- [AmICitedEshopSegmentGroupRequest](docs/Model/AmICitedEshopSegmentGroupRequest.md)
- [AmICitedEshopSegmentGroupRequestPredicatesInner](docs/Model/AmICitedEshopSegmentGroupRequestPredicatesInner.md)
- [AmICitedEshopSegmentMatrixCell](docs/Model/AmICitedEshopSegmentMatrixCell.md)
- [AmICitedEshopSegmentMatrixResponse](docs/Model/AmICitedEshopSegmentMatrixResponse.md)
- [AmICitedEshopSegmentPlan](docs/Model/AmICitedEshopSegmentPlan.md)
- [AmICitedEshopSegmentPredicateRequest](docs/Model/AmICitedEshopSegmentPredicateRequest.md)
- [AmICitedEshopSegmentRecencyBand](docs/Model/AmICitedEshopSegmentRecencyBand.md)
- [AmICitedEshopSegmentTotals](docs/Model/AmICitedEshopSegmentTotals.md)
- [AmICitedEshopSegmentTransition](docs/Model/AmICitedEshopSegmentTransition.md)
- [AmICitedEshopSegmentTransitionsResponse](docs/Model/AmICitedEshopSegmentTransitionsResponse.md)
- [AmICitedEshopSegmentsResponse](docs/Model/AmICitedEshopSegmentsResponse.md)
- [AmICitedEshopSettingsResponse](docs/Model/AmICitedEshopSettingsResponse.md)
- [AmICitedEshopSettingsUpdateRequest](docs/Model/AmICitedEshopSettingsUpdateRequest.md)
- [AmICitedEshopStatusMapEntry](docs/Model/AmICitedEshopStatusMapEntry.md)
- [AmICitedEshopStatusMapResponse](docs/Model/AmICitedEshopStatusMapResponse.md)
- [AmICitedEshopStatusMapUpsertRequest](docs/Model/AmICitedEshopStatusMapUpsertRequest.md)
- [AmICitedEshopStatusRefundProxy](docs/Model/AmICitedEshopStatusRefundProxy.md)
- [AmICitedEshopTimeToSecondOrder](docs/Model/AmICitedEshopTimeToSecondOrder.md)
- [AmICitedEshopTopCustomer](docs/Model/AmICitedEshopTopCustomer.md)
- [AmICitedEshopTradingDaySlot](docs/Model/AmICitedEshopTradingDaySlot.md)
- [AmICitedEshopValueByOrderSequence](docs/Model/AmICitedEshopValueByOrderSequence.md)
- [AmICitedEshopWeatherCorrelation](docs/Model/AmICitedEshopWeatherCorrelation.md)
- [AmICitedEshopWeatherDay](docs/Model/AmICitedEshopWeatherDay.md)
- [AmICitedEshopWeatherPlace](docs/Model/AmICitedEshopWeatherPlace.md)
- [AmICitedEshopWeatherResponse](docs/Model/AmICitedEshopWeatherResponse.md)
- [AmICitedEshopWeatherUplift](docs/Model/AmICitedEshopWeatherUplift.md)
- [AmICitedFanOutGenerateRequest](docs/Model/AmICitedFanOutGenerateRequest.md)
- [AmICitedFanOutGenerateResponse](docs/Model/AmICitedFanOutGenerateResponse.md)
- [AmICitedFanOutHistoryGroup](docs/Model/AmICitedFanOutHistoryGroup.md)
- [AmICitedFanOutHistoryQueryItem](docs/Model/AmICitedFanOutHistoryQueryItem.md)
- [AmICitedFanOutHistoryResponse](docs/Model/AmICitedFanOutHistoryResponse.md)
- [AmICitedFanOutQueryItem](docs/Model/AmICitedFanOutQueryItem.md)
- [AmICitedFanOutResponse](docs/Model/AmICitedFanOutResponse.md)
- [AmICitedFingerprintCreateRequest](docs/Model/AmICitedFingerprintCreateRequest.md)
- [AmICitedFingerprintHealthSummaryResponse](docs/Model/AmICitedFingerprintHealthSummaryResponse.md)
- [AmICitedFingerprintListResponse](docs/Model/AmICitedFingerprintListResponse.md)
- [AmICitedFingerprintResponse](docs/Model/AmICitedFingerprintResponse.md)
- [AmICitedFreshnessBand](docs/Model/AmICitedFreshnessBand.md)
- [AmICitedFreshnessImpact](docs/Model/AmICitedFreshnessImpact.md)
- [AmICitedFreshnessPoint](docs/Model/AmICitedFreshnessPoint.md)
- [AmICitedGA4AcquisitionQueriesResponse](docs/Model/AmICitedGA4AcquisitionQueriesResponse.md)
- [AmICitedGA4AcquisitionRevenueResponse](docs/Model/AmICitedGA4AcquisitionRevenueResponse.md)
- [AmICitedGA4CampaignPerformanceTimeSeriesPointResponse](docs/Model/AmICitedGA4CampaignPerformanceTimeSeriesPointResponse.md)
- [AmICitedGA4CampaignPerformanceTimeSeriesResponse](docs/Model/AmICitedGA4CampaignPerformanceTimeSeriesResponse.md)
- [AmICitedGA4CleansingDiagnosticReasonResponse](docs/Model/AmICitedGA4CleansingDiagnosticReasonResponse.md)
- [AmICitedGA4CleansingDiagnosticsResponse](docs/Model/AmICitedGA4CleansingDiagnosticsResponse.md)
- [AmICitedGA4CleansingGroupRequestInput](docs/Model/AmICitedGA4CleansingGroupRequestInput.md)
- [AmICitedGA4CleansingGroupRequestInputPredicatesInner](docs/Model/AmICitedGA4CleansingGroupRequestInputPredicatesInner.md)
- [AmICitedGA4CleansingGroupRequestOutput](docs/Model/AmICitedGA4CleansingGroupRequestOutput.md)
- [AmICitedGA4CleansingGroupRequestOutputPredicatesInner](docs/Model/AmICitedGA4CleansingGroupRequestOutputPredicatesInner.md)
- [AmICitedGA4CleansingPredicateRequest](docs/Model/AmICitedGA4CleansingPredicateRequest.md)
- [AmICitedGA4CleansingRuleRequestInput](docs/Model/AmICitedGA4CleansingRuleRequestInput.md)
- [AmICitedGA4CleansingRuleRequestOutput](docs/Model/AmICitedGA4CleansingRuleRequestOutput.md)
- [AmICitedGA4CleansingRulesReplaceRequest](docs/Model/AmICitedGA4CleansingRulesReplaceRequest.md)
- [AmICitedGA4CleansingRulesResponse](docs/Model/AmICitedGA4CleansingRulesResponse.md)
- [AmICitedGA4ConversionValueRuleRequest](docs/Model/AmICitedGA4ConversionValueRuleRequest.md)
- [AmICitedGA4ConversionsLocationTimeSeriesPointResponse](docs/Model/AmICitedGA4ConversionsLocationTimeSeriesPointResponse.md)
- [AmICitedGA4ConversionsLocationTimeSeriesResponse](docs/Model/AmICitedGA4ConversionsLocationTimeSeriesResponse.md)
- [AmICitedGA4LandingPageTimeSeriesPointResponse](docs/Model/AmICitedGA4LandingPageTimeSeriesPointResponse.md)
- [AmICitedGA4LandingPageTimeSeriesResponse](docs/Model/AmICitedGA4LandingPageTimeSeriesResponse.md)
- [AmICitedGA4PersonalDataField](docs/Model/AmICitedGA4PersonalDataField.md)
- [AmICitedGA4ReportMetadataResponse](docs/Model/AmICitedGA4ReportMetadataResponse.md)
- [AmICitedGA4ReportResponse](docs/Model/AmICitedGA4ReportResponse.md)
- [AmICitedGA4ReportResponseItemsInner](docs/Model/AmICitedGA4ReportResponseItemsInner.md)
- [AmICitedGA4SettingsResponse](docs/Model/AmICitedGA4SettingsResponse.md)
- [AmICitedGA4SettingsUpdateRequest](docs/Model/AmICitedGA4SettingsUpdateRequest.md)
- [AmICitedGa4MatchRule](docs/Model/AmICitedGa4MatchRule.md)
- [AmICitedGapBucket](docs/Model/AmICitedGapBucket.md)
- [AmICitedGeneratedImage](docs/Model/AmICitedGeneratedImage.md)
- [AmICitedHealthScoreDayResponse](docs/Model/AmICitedHealthScoreDayResponse.md)
- [AmICitedHourlyAdsOrders](docs/Model/AmICitedHourlyAdsOrders.md)
- [AmICitedHourlyAlignment](docs/Model/AmICitedHourlyAlignment.md)
- [AmICitedIdentitySpaceGenerationResponse](docs/Model/AmICitedIdentitySpaceGenerationResponse.md)
- [AmICitedIdentitySpaceListResponse](docs/Model/AmICitedIdentitySpaceListResponse.md)
- [AmICitedIdentitySpaceResponse](docs/Model/AmICitedIdentitySpaceResponse.md)
- [AmICitedIdentitySpaceUpsertRequest](docs/Model/AmICitedIdentitySpaceUpsertRequest.md)
- [AmICitedImageGenerateRequest](docs/Model/AmICitedImageGenerateRequest.md)
- [AmICitedImageGenerateResponse](docs/Model/AmICitedImageGenerateResponse.md)
- [AmICitedImportConfirmRequest](docs/Model/AmICitedImportConfirmRequest.md)
- [AmICitedImportOptionResponse](docs/Model/AmICitedImportOptionResponse.md)
- [AmICitedImportOptionsRequest](docs/Model/AmICitedImportOptionsRequest.md)
- [AmICitedImportOptionsResponse](docs/Model/AmICitedImportOptionsResponse.md)
- [AmICitedImportQuoteRequest](docs/Model/AmICitedImportQuoteRequest.md)
- [AmICitedImportQuoteResponse](docs/Model/AmICitedImportQuoteResponse.md)
- [AmICitedImportantEventProfileResponse](docs/Model/AmICitedImportantEventProfileResponse.md)
- [AmICitedImportantEventProfileUpdateRequest](docs/Model/AmICitedImportantEventProfileUpdateRequest.md)
- [AmICitedInboxEntryResponse](docs/Model/AmICitedInboxEntryResponse.md)
- [AmICitedInboxListResponse](docs/Model/AmICitedInboxListResponse.md)
- [AmICitedInboxUnreadCountResponse](docs/Model/AmICitedInboxUnreadCountResponse.md)
- [AmICitedIncrementalityComparison](docs/Model/AmICitedIncrementalityComparison.md)
- [AmICitedIndexBloatAgeBandResponse](docs/Model/AmICitedIndexBloatAgeBandResponse.md)
- [AmICitedIndexBloatCoverageResponse](docs/Model/AmICitedIndexBloatCoverageResponse.md)
- [AmICitedIndexBloatDateRangeResponse](docs/Model/AmICitedIndexBloatDateRangeResponse.md)
- [AmICitedIndexBloatDirectoryResponse](docs/Model/AmICitedIndexBloatDirectoryResponse.md)
- [AmICitedIndexBloatFunnelResponse](docs/Model/AmICitedIndexBloatFunnelResponse.md)
- [AmICitedIndexBloatResponse](docs/Model/AmICitedIndexBloatResponse.md)
- [AmICitedIndexBloatRowResponse](docs/Model/AmICitedIndexBloatRowResponse.md)
- [AmICitedIndexBloatSitemapResponse](docs/Model/AmICitedIndexBloatSitemapResponse.md)
- [AmICitedIndexBloatThresholdsResponse](docs/Model/AmICitedIndexBloatThresholdsResponse.md)
- [AmICitedIndexBloatTimelinePointResponse](docs/Model/AmICitedIndexBloatTimelinePointResponse.md)
- [AmICitedIndexBloatTimelineResponse](docs/Model/AmICitedIndexBloatTimelineResponse.md)
- [AmICitedIndexBloatVerdictResponse](docs/Model/AmICitedIndexBloatVerdictResponse.md)
- [AmICitedInstagramReportResponse](docs/Model/AmICitedInstagramReportResponse.md)
- [AmICitedIntentBandSeries](docs/Model/AmICitedIntentBandSeries.md)
- [AmICitedIntentSeriesPoint](docs/Model/AmICitedIntentSeriesPoint.md)
- [AmICitedIntentSeriesResponse](docs/Model/AmICitedIntentSeriesResponse.md)
- [AmICitedInverseGapPromptResponse](docs/Model/AmICitedInverseGapPromptResponse.md)
- [AmICitedInverseGapPromptsResponse](docs/Model/AmICitedInverseGapPromptsResponse.md)
- [AmICitedInverseGapResponse](docs/Model/AmICitedInverseGapResponse.md)
- [AmICitedInverseGapRowResponse](docs/Model/AmICitedInverseGapRowResponse.md)
- [AmICitedInverseGapThresholdsResponse](docs/Model/AmICitedInverseGapThresholdsResponse.md)
- [AmICitedInvisibleWinnerCoverageResponse](docs/Model/AmICitedInvisibleWinnerCoverageResponse.md)
- [AmICitedInvisibleWinnerRowResponse](docs/Model/AmICitedInvisibleWinnerRowResponse.md)
- [AmICitedInvisibleWinnerThresholdsResponse](docs/Model/AmICitedInvisibleWinnerThresholdsResponse.md)
- [AmICitedInvisibleWinnersResponse](docs/Model/AmICitedInvisibleWinnersResponse.md)
- [AmICitedIssueResponse](docs/Model/AmICitedIssueResponse.md)
- [AmICitedIssueScanAiAnswersResponse](docs/Model/AmICitedIssueScanAiAnswersResponse.md)
- [AmICitedIssueScanAnswerCellResponse](docs/Model/AmICitedIssueScanAnswerCellResponse.md)
- [AmICitedIssueScanRequest](docs/Model/AmICitedIssueScanRequest.md)
- [AmICitedIssueScanResponse](docs/Model/AmICitedIssueScanResponse.md)
- [AmICitedIssueScanStageResponse](docs/Model/AmICitedIssueScanStageResponse.md)
- [AmICitedIssueStatusRequest](docs/Model/AmICitedIssueStatusRequest.md)
- [AmICitedIssueWeeklyAgentRequest](docs/Model/AmICitedIssueWeeklyAgentRequest.md)
- [AmICitedIssuesResponse](docs/Model/AmICitedIssuesResponse.md)
- [AmICitedItemCountBucket](docs/Model/AmICitedItemCountBucket.md)
- [AmICitedKeywordPagePairResponse](docs/Model/AmICitedKeywordPagePairResponse.md)
- [AmICitedKeywordPagePairsDateRangeResponse](docs/Model/AmICitedKeywordPagePairsDateRangeResponse.md)
- [AmICitedKeywordPagePairsResponse](docs/Model/AmICitedKeywordPagePairsResponse.md)
- [AmICitedKpiMetric](docs/Model/AmICitedKpiMetric.md)
- [AmICitedLagAssociation](docs/Model/AmICitedLagAssociation.md)
- [AmICitedLandingPageRowResponse](docs/Model/AmICitedLandingPageRowResponse.md)
- [AmICitedLlmsTxtRunRequest](docs/Model/AmICitedLlmsTxtRunRequest.md)
- [AmICitedLlmsTxtRunResponse](docs/Model/AmICitedLlmsTxtRunResponse.md)
- [AmICitedLocalResultOutcomeItem](docs/Model/AmICitedLocalResultOutcomeItem.md)
- [AmICitedLocalResultsSubmitRequest](docs/Model/AmICitedLocalResultsSubmitRequest.md)
- [AmICitedLocalResultsSubmitResponse](docs/Model/AmICitedLocalResultsSubmitResponse.md)
- [AmICitedMCPClientConnection](docs/Model/AmICitedMCPClientConnection.md)
- [AmICitedMCPConnectionResponse](docs/Model/AmICitedMCPConnectionResponse.md)
- [AmICitedMCPConnectionsResponse](docs/Model/AmICitedMCPConnectionsResponse.md)
- [AmICitedMCPToolSummary](docs/Model/AmICitedMCPToolSummary.md)
- [AmICitedMarginCorridorPoint](docs/Model/AmICitedMarginCorridorPoint.md)
- [AmICitedMarketingChannelCost](docs/Model/AmICitedMarketingChannelCost.md)
- [AmICitedMarketingChannelDayImportResponse](docs/Model/AmICitedMarketingChannelDayImportResponse.md)
- [AmICitedMarketingChannelDayResponse](docs/Model/AmICitedMarketingChannelDayResponse.md)
- [AmICitedMarketingChannelResponse](docs/Model/AmICitedMarketingChannelResponse.md)
- [AmICitedMarketingChannelUpsertRequest](docs/Model/AmICitedMarketingChannelUpsertRequest.md)
- [AmICitedMarketingSpendSourceDay](docs/Model/AmICitedMarketingSpendSourceDay.md)
- [AmICitedMatchedPromptResponse](docs/Model/AmICitedMatchedPromptResponse.md)
- [AmICitedMetaCampaignAssignment](docs/Model/AmICitedMetaCampaignAssignment.md)
- [AmICitedMetaCampaignAssignmentsResponse](docs/Model/AmICitedMetaCampaignAssignmentsResponse.md)
- [AmICitedMetaCampaignOtherDomain](docs/Model/AmICitedMetaCampaignOtherDomain.md)
- [AmICitedMetaCampaignScope](docs/Model/AmICitedMetaCampaignScope.md)
- [AmICitedMetaCampaignScopeRequest](docs/Model/AmICitedMetaCampaignScopeRequest.md)
- [AmICitedMetaScalingResponse](docs/Model/AmICitedMetaScalingResponse.md)
- [AmICitedMetricsRange](docs/Model/AmICitedMetricsRange.md)
- [AmICitedMetricsTimeseries](docs/Model/AmICitedMetricsTimeseries.md)
- [AmICitedMetricsTimeseriesRow](docs/Model/AmICitedMetricsTimeseriesRow.md)
- [AmICitedMonitoringAllowanceItem](docs/Model/AmICitedMonitoringAllowanceItem.md)
- [AmICitedMonitoringAllowanceResponse](docs/Model/AmICitedMonitoringAllowanceResponse.md)
- [AmICitedMonitoringDeltaResponse](docs/Model/AmICitedMonitoringDeltaResponse.md)
- [AmICitedMonitoringForecastResponse](docs/Model/AmICitedMonitoringForecastResponse.md)
- [AmICitedMonitoringItemResponse](docs/Model/AmICitedMonitoringItemResponse.md)
- [AmICitedMonitoringOverrides](docs/Model/AmICitedMonitoringOverrides.md)
- [AmICitedMonitoringPreviewRequest](docs/Model/AmICitedMonitoringPreviewRequest.md)
- [AmICitedMonitoringPreviewResponse](docs/Model/AmICitedMonitoringPreviewResponse.md)
- [AmICitedMonitoringProjectedAllowanceItem](docs/Model/AmICitedMonitoringProjectedAllowanceItem.md)
- [AmICitedMonitoringProjectedAllowanceResponse](docs/Model/AmICitedMonitoringProjectedAllowanceResponse.md)
- [AmICitedMonitoringProposal](docs/Model/AmICitedMonitoringProposal.md)
- [AmICitedMonitoringProposalPrompt](docs/Model/AmICitedMonitoringProposalPrompt.md)
- [AmICitedMonitoringSummaryResponse](docs/Model/AmICitedMonitoringSummaryResponse.md)
- [AmICitedMonthlyRevenueSplit](docs/Model/AmICitedMonthlyRevenueSplit.md)
- [AmICitedNGramGraphResponse](docs/Model/AmICitedNGramGraphResponse.md)
- [AmICitedNGramRowResponse](docs/Model/AmICitedNGramRowResponse.md)
- [AmICitedNGramWordLinkResponse](docs/Model/AmICitedNGramWordLinkResponse.md)
- [AmICitedNGramWordNodeResponse](docs/Model/AmICitedNGramWordNodeResponse.md)
- [AmICitedNGramsResponse](docs/Model/AmICitedNGramsResponse.md)
- [AmICitedObservedAd](docs/Model/AmICitedObservedAd.md)
- [AmICitedObservedAdsResponse](docs/Model/AmICitedObservedAdsResponse.md)
- [AmICitedObservedAdsTotals](docs/Model/AmICitedObservedAdsTotals.md)
- [AmICitedOnboardingIntegration](docs/Model/AmICitedOnboardingIntegration.md)
- [AmICitedOnboardingIntegrationsRequest](docs/Model/AmICitedOnboardingIntegrationsRequest.md)
- [AmICitedOpportunitiesResponse](docs/Model/AmICitedOpportunitiesResponse.md)
- [AmICitedOrderFrequencyBucket](docs/Model/AmICitedOrderFrequencyBucket.md)
- [AmICitedOrderSizeBucket](docs/Model/AmICitedOrderSizeBucket.md)
- [AmICitedOrganicLiftChannelDay](docs/Model/AmICitedOrganicLiftChannelDay.md)
- [AmICitedOrganicLiftDay](docs/Model/AmICitedOrganicLiftDay.md)
- [AmICitedPageReadinessResponse](docs/Model/AmICitedPageReadinessResponse.md)
- [AmICitedPaidGapCoverageResponse](docs/Model/AmICitedPaidGapCoverageResponse.md)
- [AmICitedPaidGapCurrencyResponse](docs/Model/AmICitedPaidGapCurrencyResponse.md)
- [AmICitedPaidGapDateRangeResponse](docs/Model/AmICitedPaidGapDateRangeResponse.md)
- [AmICitedPaidGapRowResponse](docs/Model/AmICitedPaidGapRowResponse.md)
- [AmICitedPaidGapThresholdsResponse](docs/Model/AmICitedPaidGapThresholdsResponse.md)
- [AmICitedPaidGapsResponse](docs/Model/AmICitedPaidGapsResponse.md)
- [AmICitedPaidKeywordPagePairResponse](docs/Model/AmICitedPaidKeywordPagePairResponse.md)
- [AmICitedPaidKeywordPagePairsDateRangeResponse](docs/Model/AmICitedPaidKeywordPagePairsDateRangeResponse.md)
- [AmICitedPaidKeywordPagePairsResponse](docs/Model/AmICitedPaidKeywordPagePairsResponse.md)
- [AmICitedPaidOrganicLift](docs/Model/AmICitedPaidOrganicLift.md)
- [AmICitedPendingMartPartitionResponse](docs/Model/AmICitedPendingMartPartitionResponse.md)
- [AmICitedPeriodAlignment](docs/Model/AmICitedPeriodAlignment.md)
- [AmICitedPlatform](docs/Model/AmICitedPlatform.md)
- [AmICitedPlatformConnectionResponse](docs/Model/AmICitedPlatformConnectionResponse.md)
- [AmICitedPlatformConnectionUpsertRequest](docs/Model/AmICitedPlatformConnectionUpsertRequest.md)
- [AmICitedPlatformConnectionsResponse](docs/Model/AmICitedPlatformConnectionsResponse.md)
- [AmICitedPlatformCoverageResponse](docs/Model/AmICitedPlatformCoverageResponse.md)
- [AmICitedPlatformEntry](docs/Model/AmICitedPlatformEntry.md)
- [AmICitedPlatformPath](docs/Model/AmICitedPlatformPath.md)
- [AmICitedPlatformPreviewCard](docs/Model/AmICitedPlatformPreviewCard.md)
- [AmICitedPlatformPreviewHeadline](docs/Model/AmICitedPlatformPreviewHeadline.md)
- [AmICitedPlatformPreviewHour](docs/Model/AmICitedPlatformPreviewHour.md)
- [AmICitedPlatformPreviewRow](docs/Model/AmICitedPlatformPreviewRow.md)
- [AmICitedPlatformPreviewsResponse](docs/Model/AmICitedPlatformPreviewsResponse.md)
- [AmICitedPlatformSyncState](docs/Model/AmICitedPlatformSyncState.md)
- [AmICitedPlatformSyncStatusResponse](docs/Model/AmICitedPlatformSyncStatusResponse.md)
- [AmICitedPromptArticleItem](docs/Model/AmICitedPromptArticleItem.md)
- [AmICitedPromptArticlesResponse](docs/Model/AmICitedPromptArticlesResponse.md)
- [AmICitedPromptBrand](docs/Model/AmICitedPromptBrand.md)
- [AmICitedPromptBulkCountryRequest](docs/Model/AmICitedPromptBulkCountryRequest.md)
- [AmICitedPromptBulkCountryResponse](docs/Model/AmICitedPromptBulkCountryResponse.md)
- [AmICitedPromptBulkCreateRequest](docs/Model/AmICitedPromptBulkCreateRequest.md)
- [AmICitedPromptBulkDeleteRequest](docs/Model/AmICitedPromptBulkDeleteRequest.md)
- [AmICitedPromptBulkLookupRequest](docs/Model/AmICitedPromptBulkLookupRequest.md)
- [AmICitedPromptBulkProvidersRequest](docs/Model/AmICitedPromptBulkProvidersRequest.md)
- [AmICitedPromptBulkReprocessRequest](docs/Model/AmICitedPromptBulkReprocessRequest.md)
- [AmICitedPromptBulkReprocessResponse](docs/Model/AmICitedPromptBulkReprocessResponse.md)
- [AmICitedPromptBulkResultResponse](docs/Model/AmICitedPromptBulkResultResponse.md)
- [AmICitedPromptBulkScheduleRequest](docs/Model/AmICitedPromptBulkScheduleRequest.md)
- [AmICitedPromptBulkTagRequest](docs/Model/AmICitedPromptBulkTagRequest.md)
- [AmICitedPromptCompetitorRank](docs/Model/AmICitedPromptCompetitorRank.md)
- [AmICitedPromptCreateRequest](docs/Model/AmICitedPromptCreateRequest.md)
- [AmICitedPromptDetailBrand](docs/Model/AmICitedPromptDetailBrand.md)
- [AmICitedPromptDetailInfo](docs/Model/AmICitedPromptDetailInfo.md)
- [AmICitedPromptDetailMention](docs/Model/AmICitedPromptDetailMention.md)
- [AmICitedPromptDetailResponse](docs/Model/AmICitedPromptDetailResponse.md)
- [AmICitedPromptDetailResponseEntry](docs/Model/AmICitedPromptDetailResponseEntry.md)
- [AmICitedPromptDetailSource](docs/Model/AmICitedPromptDetailSource.md)
- [AmICitedPromptDetailTotals](docs/Model/AmICitedPromptDetailTotals.md)
- [AmICitedPromptDetailTrend](docs/Model/AmICitedPromptDetailTrend.md)
- [AmICitedPromptEngine](docs/Model/AmICitedPromptEngine.md)
- [AmICitedPromptExportCsvRequest](docs/Model/AmICitedPromptExportCsvRequest.md)
- [AmICitedPromptExportResponse](docs/Model/AmICitedPromptExportResponse.md)
- [AmICitedPromptFanOutSuggestion](docs/Model/AmICitedPromptFanOutSuggestion.md)
- [AmICitedPromptFanOutSuggestionsResponse](docs/Model/AmICitedPromptFanOutSuggestionsResponse.md)
- [AmICitedPromptGenerateRequest](docs/Model/AmICitedPromptGenerateRequest.md)
- [AmICitedPromptListResponse](docs/Model/AmICitedPromptListResponse.md)
- [AmICitedPromptMetricRow](docs/Model/AmICitedPromptMetricRow.md)
- [AmICitedPromptReprocessResponse](docs/Model/AmICitedPromptReprocessResponse.md)
- [AmICitedPromptResponse](docs/Model/AmICitedPromptResponse.md)
- [AmICitedPromptResponseHistoryResponse](docs/Model/AmICitedPromptResponseHistoryResponse.md)
- [AmICitedPromptResponseRun](docs/Model/AmICitedPromptResponseRun.md)
- [AmICitedPromptSchedule](docs/Model/AmICitedPromptSchedule.md)
- [AmICitedPromptSourceSignalComparison](docs/Model/AmICitedPromptSourceSignalComparison.md)
- [AmICitedPromptSourceSignalCoverage](docs/Model/AmICitedPromptSourceSignalCoverage.md)
- [AmICitedPromptSourceSignalRow](docs/Model/AmICitedPromptSourceSignalRow.md)
- [AmICitedPromptSourceSignalSource](docs/Model/AmICitedPromptSourceSignalSource.md)
- [AmICitedPromptSourceUnmeasured](docs/Model/AmICitedPromptSourceUnmeasured.md)
- [AmICitedPromptStat](docs/Model/AmICitedPromptStat.md)
- [AmICitedPromptStatus](docs/Model/AmICitedPromptStatus.md)
- [AmICitedPromptSuggestionListResponse](docs/Model/AmICitedPromptSuggestionListResponse.md)
- [AmICitedPromptSuggestionRecordRequest](docs/Model/AmICitedPromptSuggestionRecordRequest.md)
- [AmICitedPromptSuggestionResponse](docs/Model/AmICitedPromptSuggestionResponse.md)
- [AmICitedPromptSuggestionsResponse](docs/Model/AmICitedPromptSuggestionsResponse.md)
- [AmICitedPromptTrendProvider](docs/Model/AmICitedPromptTrendProvider.md)
- [AmICitedPromptTrendSeries](docs/Model/AmICitedPromptTrendSeries.md)
- [AmICitedPromptUpdateRequest](docs/Model/AmICitedPromptUpdateRequest.md)
- [AmICitedPromptsMetricsResponse](docs/Model/AmICitedPromptsMetricsResponse.md)
- [AmICitedPromptsStats](docs/Model/AmICitedPromptsStats.md)
- [AmICitedProviderCitationRateResponse](docs/Model/AmICitedProviderCitationRateResponse.md)
- [AmICitedProviderListResponse](docs/Model/AmICitedProviderListResponse.md)
- [AmICitedProviderResponse](docs/Model/AmICitedProviderResponse.md)
- [AmICitedProviderSourcesResponse](docs/Model/AmICitedProviderSourcesResponse.md)
- [AmICitedPublicArticlePrompt](docs/Model/AmICitedPublicArticlePrompt.md)
- [AmICitedPublicArticleResponse](docs/Model/AmICitedPublicArticleResponse.md)
- [AmICitedQuadrantAxesResponse](docs/Model/AmICitedQuadrantAxesResponse.md)
- [AmICitedQuadrantDateRangeResponse](docs/Model/AmICitedQuadrantDateRangeResponse.md)
- [AmICitedQuadrantPointResponse](docs/Model/AmICitedQuadrantPointResponse.md)
- [AmICitedQuadrantResponse](docs/Model/AmICitedQuadrantResponse.md)
- [AmICitedQuadrantSplitResponse](docs/Model/AmICitedQuadrantSplitResponse.md)
- [AmICitedQueryCoverageDateRangeResponse](docs/Model/AmICitedQueryCoverageDateRangeResponse.md)
- [AmICitedQueryCoverageResponse](docs/Model/AmICitedQueryCoverageResponse.md)
- [AmICitedQueryCoverageRowResponse](docs/Model/AmICitedQueryCoverageRowResponse.md)
- [AmICitedQueryCoverageSummaryResponse](docs/Model/AmICitedQueryCoverageSummaryResponse.md)
- [AmICitedQueryFanOutRunRequest](docs/Model/AmICitedQueryFanOutRunRequest.md)
- [AmICitedQueryFanOutRunResponse](docs/Model/AmICitedQueryFanOutRunResponse.md)
- [AmICitedRankedKeywordMonthlySearchResponse](docs/Model/AmICitedRankedKeywordMonthlySearchResponse.md)
- [AmICitedRankedKeywordResponse](docs/Model/AmICitedRankedKeywordResponse.md)
- [AmICitedRankedKeywordsRequest](docs/Model/AmICitedRankedKeywordsRequest.md)
- [AmICitedRankedKeywordsResponse](docs/Model/AmICitedRankedKeywordsResponse.md)
- [AmICitedReceivedReportScheduleListResponse](docs/Model/AmICitedReceivedReportScheduleListResponse.md)
- [AmICitedReceivedReportScheduleResponse](docs/Model/AmICitedReceivedReportScheduleResponse.md)
- [AmICitedRecentMention](docs/Model/AmICitedRecentMention.md)
- [AmICitedReportDateRangeResponse](docs/Model/AmICitedReportDateRangeResponse.md)
- [AmICitedReportHealthResponse](docs/Model/AmICitedReportHealthResponse.md)
- [AmICitedReportScheduleCreateRequest](docs/Model/AmICitedReportScheduleCreateRequest.md)
- [AmICitedReportScheduleListResponse](docs/Model/AmICitedReportScheduleListResponse.md)
- [AmICitedReportScheduleResponse](docs/Model/AmICitedReportScheduleResponse.md)
- [AmICitedReportScheduleSendResponse](docs/Model/AmICitedReportScheduleSendResponse.md)
- [AmICitedReportScheduleUpdateRequest](docs/Model/AmICitedReportScheduleUpdateRequest.md)
- [AmICitedResponseAd](docs/Model/AmICitedResponseAd.md)
- [AmICitedResponseProduct](docs/Model/AmICitedResponseProduct.md)
- [AmICitedRevenueBucket](docs/Model/AmICitedRevenueBucket.md)
- [AmICitedSearchLengthResponse](docs/Model/AmICitedSearchLengthResponse.md)
- [AmICitedSearchLengthRowResponse](docs/Model/AmICitedSearchLengthRowResponse.md)
- [AmICitedSegmentItem](docs/Model/AmICitedSegmentItem.md)
- [AmICitedSentimentAnswerBrand](docs/Model/AmICitedSentimentAnswerBrand.md)
- [AmICitedSentimentAnswerResponse](docs/Model/AmICitedSentimentAnswerResponse.md)
- [AmICitedSentimentBands](docs/Model/AmICitedSentimentBands.md)
- [AmICitedSentimentBrand](docs/Model/AmICitedSentimentBrand.md)
- [AmICitedSentimentBrandProduct](docs/Model/AmICitedSentimentBrandProduct.md)
- [AmICitedSentimentCompetitors](docs/Model/AmICitedSentimentCompetitors.md)
- [AmICitedSentimentCoverage](docs/Model/AmICitedSentimentCoverage.md)
- [AmICitedSentimentDay](docs/Model/AmICitedSentimentDay.md)
- [AmICitedSentimentMention](docs/Model/AmICitedSentimentMention.md)
- [AmICitedSentimentMentionsResponse](docs/Model/AmICitedSentimentMentionsResponse.md)
- [AmICitedSentimentOthers](docs/Model/AmICitedSentimentOthers.md)
- [AmICitedSentimentProvider](docs/Model/AmICitedSentimentProvider.md)
- [AmICitedSentimentResponse](docs/Model/AmICitedSentimentResponse.md)
- [AmICitedSeriesMeta](docs/Model/AmICitedSeriesMeta.md)
- [AmICitedSerpFeature](docs/Model/AmICitedSerpFeature.md)
- [AmICitedSerpFeatureEntry](docs/Model/AmICitedSerpFeatureEntry.md)
- [AmICitedSerpFeatures](docs/Model/AmICitedSerpFeatures.md)
- [AmICitedSetupStatusResponse](docs/Model/AmICitedSetupStatusResponse.md)
- [AmICitedShareOfSearchDateRangeResponse](docs/Model/AmICitedShareOfSearchDateRangeResponse.md)
- [AmICitedShareOfSearchPlatformResponse](docs/Model/AmICitedShareOfSearchPlatformResponse.md)
- [AmICitedShareOfSearchPointResponse](docs/Model/AmICitedShareOfSearchPointResponse.md)
- [AmICitedShareOfSearchResponse](docs/Model/AmICitedShareOfSearchResponse.md)
- [AmICitedShareOfSearchSeriesResponse](docs/Model/AmICitedShareOfSearchSeriesResponse.md)
- [AmICitedShoppingDay](docs/Model/AmICitedShoppingDay.md)
- [AmICitedShoppingMetricsResponse](docs/Model/AmICitedShoppingMetricsResponse.md)
- [AmICitedShoppingProduct](docs/Model/AmICitedShoppingProduct.md)
- [AmICitedShoppingProductPrompt](docs/Model/AmICitedShoppingProductPrompt.md)
- [AmICitedShoppingSeller](docs/Model/AmICitedShoppingSeller.md)
- [AmICitedShoppingTotals](docs/Model/AmICitedShoppingTotals.md)
- [AmICitedSiteHealthRunRequest](docs/Model/AmICitedSiteHealthRunRequest.md)
- [AmICitedSiteHealthRunResponse](docs/Model/AmICitedSiteHealthRunResponse.md)
- [AmICitedSiteOperatorRowResponse](docs/Model/AmICitedSiteOperatorRowResponse.md)
- [AmICitedSiteOperatorTimelineResponse](docs/Model/AmICitedSiteOperatorTimelineResponse.md)
- [AmICitedSiteOperatorsResponse](docs/Model/AmICitedSiteOperatorsResponse.md)
- [AmICitedSiteTimelineOthersResponse](docs/Model/AmICitedSiteTimelineOthersResponse.md)
- [AmICitedSiteTimelineSeriesResponse](docs/Model/AmICitedSiteTimelineSeriesResponse.md)
- [AmICitedSourceDetailPage](docs/Model/AmICitedSourceDetailPage.md)
- [AmICitedSourceDetailResponse](docs/Model/AmICitedSourceDetailResponse.md)
- [AmICitedSourceDetailResponseRow](docs/Model/AmICitedSourceDetailResponseRow.md)
- [AmICitedSourceDomainRow](docs/Model/AmICitedSourceDomainRow.md)
- [AmICitedSourceDomainSeries](docs/Model/AmICitedSourceDomainSeries.md)
- [AmICitedSourceFreshness](docs/Model/AmICitedSourceFreshness.md)
- [AmICitedSourceGroupsResponse](docs/Model/AmICitedSourceGroupsResponse.md)
- [AmICitedSourceListResponse](docs/Model/AmICitedSourceListResponse.md)
- [AmICitedSourceProviderSeries](docs/Model/AmICitedSourceProviderSeries.md)
- [AmICitedSourceResponse](docs/Model/AmICitedSourceResponse.md)
- [AmICitedSourceSubredditRow](docs/Model/AmICitedSourceSubredditRow.md)
- [AmICitedSourceUrlRow](docs/Model/AmICitedSourceUrlRow.md)
- [AmICitedSourceUrlSeries](docs/Model/AmICitedSourceUrlSeries.md)
- [AmICitedSourceUrlsResponse](docs/Model/AmICitedSourceUrlsResponse.md)
- [AmICitedSourceWebVitals](docs/Model/AmICitedSourceWebVitals.md)
- [AmICitedSourcesMetricsResponse](docs/Model/AmICitedSourcesMetricsResponse.md)
- [AmICitedSourcesStats](docs/Model/AmICitedSourcesStats.md)
- [AmICitedSpendBucketEffectiveness](docs/Model/AmICitedSpendBucketEffectiveness.md)
- [AmICitedSpendReconciliation](docs/Model/AmICitedSpendReconciliation.md)
- [AmICitedStrikingDistanceBandResponse](docs/Model/AmICitedStrikingDistanceBandResponse.md)
- [AmICitedStrikingDistanceDateRangeResponse](docs/Model/AmICitedStrikingDistanceDateRangeResponse.md)
- [AmICitedStrikingDistanceEngineResponse](docs/Model/AmICitedStrikingDistanceEngineResponse.md)
- [AmICitedStrikingDistanceMoneyResponse](docs/Model/AmICitedStrikingDistanceMoneyResponse.md)
- [AmICitedStrikingDistancePageResponse](docs/Model/AmICitedStrikingDistancePageResponse.md)
- [AmICitedStrikingDistanceQueryResponse](docs/Model/AmICitedStrikingDistanceQueryResponse.md)
- [AmICitedStrikingDistanceResponse](docs/Model/AmICitedStrikingDistanceResponse.md)
- [AmICitedStrikingDistanceUpsideResponse](docs/Model/AmICitedStrikingDistanceUpsideResponse.md)
- [AmICitedSubLabelCost](docs/Model/AmICitedSubLabelCost.md)
- [AmICitedSyncReadinessResponse](docs/Model/AmICitedSyncReadinessResponse.md)
- [AmICitedTagCreateRequest](docs/Model/AmICitedTagCreateRequest.md)
- [AmICitedTagResponse](docs/Model/AmICitedTagResponse.md)
- [AmICitedTagUpdateRequest](docs/Model/AmICitedTagUpdateRequest.md)
- [AmICitedTimeToNth](docs/Model/AmICitedTimeToNth.md)
- [AmICitedTopDomainEntry](docs/Model/AmICitedTopDomainEntry.md)
- [AmICitedTopDomainsResponse](docs/Model/AmICitedTopDomainsResponse.md)
- [AmICitedTopSource](docs/Model/AmICitedTopSource.md)
- [AmICitedTrafficChannelRow](docs/Model/AmICitedTrafficChannelRow.md)
- [AmICitedTrafficPageTypeRow](docs/Model/AmICitedTrafficPageTypeRow.md)
- [AmICitedTrafficScopeSeries](docs/Model/AmICitedTrafficScopeSeries.md)
- [AmICitedTrafficSegmentRow](docs/Model/AmICitedTrafficSegmentRow.md)
- [AmICitedTrafficSeriesPoint](docs/Model/AmICitedTrafficSeriesPoint.md)
- [AmICitedTrafficSeriesResponse](docs/Model/AmICitedTrafficSeriesResponse.md)
- [AmICitedTrafficSourcePoint](docs/Model/AmICitedTrafficSourcePoint.md)
- [AmICitedTrafficSourcesResponse](docs/Model/AmICitedTrafficSourcesResponse.md)
- [AmICitedTransitionTiming](docs/Model/AmICitedTransitionTiming.md)
- [AmICitedUnifiedKeywordBrandSplitResponse](docs/Model/AmICitedUnifiedKeywordBrandSplitResponse.md)
- [AmICitedUnifiedKeywordIntentBucket](docs/Model/AmICitedUnifiedKeywordIntentBucket.md)
- [AmICitedUnifiedKeywordMoneyResponse](docs/Model/AmICitedUnifiedKeywordMoneyResponse.md)
- [AmICitedUnifiedKeywordOrganicMetricsResponse](docs/Model/AmICitedUnifiedKeywordOrganicMetricsResponse.md)
- [AmICitedUnifiedKeywordOrganicTotalsResponse](docs/Model/AmICitedUnifiedKeywordOrganicTotalsResponse.md)
- [AmICitedUnifiedKeywordPlatformResponse](docs/Model/AmICitedUnifiedKeywordPlatformResponse.md)
- [AmICitedUnifiedKeywordResponse](docs/Model/AmICitedUnifiedKeywordResponse.md)
- [AmICitedUnifiedKeywordSourceFreshnessResponse](docs/Model/AmICitedUnifiedKeywordSourceFreshnessResponse.md)
- [AmICitedUnifiedKeywordsResponse](docs/Model/AmICitedUnifiedKeywordsResponse.md)
- [AmICitedUnifiedOrganicResponse](docs/Model/AmICitedUnifiedOrganicResponse.md)
- [AmICitedUnifiedPageMoneyResponse](docs/Model/AmICitedUnifiedPageMoneyResponse.md)
- [AmICitedUnifiedPageOrganicResponse](docs/Model/AmICitedUnifiedPageOrganicResponse.md)
- [AmICitedUnifiedPagePaidResponse](docs/Model/AmICitedUnifiedPagePaidResponse.md)
- [AmICitedUnifiedPageResponse](docs/Model/AmICitedUnifiedPageResponse.md)
- [AmICitedUnifiedPageValueFigureResponse](docs/Model/AmICitedUnifiedPageValueFigureResponse.md)
- [AmICitedUnifiedPagesDateRangeResponse](docs/Model/AmICitedUnifiedPagesDateRangeResponse.md)
- [AmICitedUnifiedPagesPlatformResponse](docs/Model/AmICitedUnifiedPagesPlatformResponse.md)
- [AmICitedUnifiedPagesResponse](docs/Model/AmICitedUnifiedPagesResponse.md)
- [AmICitedUnifiedPaidResponse](docs/Model/AmICitedUnifiedPaidResponse.md)
- [AmICitedUsageFeatureResponse](docs/Model/AmICitedUsageFeatureResponse.md)
- [AmICitedUsageResponse](docs/Model/AmICitedUsageResponse.md)
- [AmICitedValueBySequence](docs/Model/AmICitedValueBySequence.md)
- [AmICitedWaterfallBucketResponse](docs/Model/AmICitedWaterfallBucketResponse.md)
- [AmICitedWaterfallChannelResponse](docs/Model/AmICitedWaterfallChannelResponse.md)
- [AmICitedWaterfallContributorResponse](docs/Model/AmICitedWaterfallContributorResponse.md)
- [AmICitedWaterfallPeriodResponse](docs/Model/AmICitedWaterfallPeriodResponse.md)
- [AmICitedWatermarkDetectionRunResponse](docs/Model/AmICitedWatermarkDetectionRunResponse.md)
- [AmICitedWatermarkRemovalRunResponse](docs/Model/AmICitedWatermarkRemovalRunResponse.md)
- [AmICitedWatermarkRunRequest](docs/Model/AmICitedWatermarkRunRequest.md)
- [AmICitedWebDataHealthCheckResponse](docs/Model/AmICitedWebDataHealthCheckResponse.md)
- [AmICitedWebDataHealthResponse](docs/Model/AmICitedWebDataHealthResponse.md)
- [AmICitedWeekdayEffectiveness](docs/Model/AmICitedWeekdayEffectiveness.md)
- [AmICitedWeeklyAgentResponse](docs/Model/AmICitedWeeklyAgentResponse.md)
- [AmICitedWeeklyAgentRunResponse](docs/Model/AmICitedWeeklyAgentRunResponse.md)
- [AmICitedWeeklyReturningShare](docs/Model/AmICitedWeeklyReturningShare.md)
- [AmICitedWorkspaceOverviewResponse](docs/Model/AmICitedWorkspaceOverviewResponse.md)
- [AnchorSearchAnalysisRequest](docs/Model/AnchorSearchAnalysisRequest.md)
- [AnchorSearchAnalysisResponse](docs/Model/AnchorSearchAnalysisResponse.md)
- [AnchorSearchBin](docs/Model/AnchorSearchBin.md)
- [AnchorSearchCorrelations](docs/Model/AnchorSearchCorrelations.md)
- [AnchorSearchCoverage](docs/Model/AnchorSearchCoverage.md)
- [AnchorSearchDensity](docs/Model/AnchorSearchDensity.md)
- [AnchorSearchDensityCell](docs/Model/AnchorSearchDensityCell.md)
- [AnchorSearchDensitySeries](docs/Model/AnchorSearchDensitySeries.md)
- [AnchorSearchGraphSnapshot](docs/Model/AnchorSearchGraphSnapshot.md)
- [AnchorSearchLinkScope](docs/Model/AnchorSearchLinkScope.md)
- [AnchorSearchMatchMode](docs/Model/AnchorSearchMatchMode.md)
- [AnchorSearchMetricPeriod](docs/Model/AnchorSearchMetricPeriod.md)
- [AnchorSearchRow](docs/Model/AnchorSearchRow.md)
- [AnchorSearchRows](docs/Model/AnchorSearchRows.md)
- [AnchorSearchScatter](docs/Model/AnchorSearchScatter.md)
- [AnchorSearchScope](docs/Model/AnchorSearchScope.md)
- [AnchorSearchSort](docs/Model/AnchorSearchSort.md)
- [AnchorSearchSummary](docs/Model/AnchorSearchSummary.md)
- [AnchorType](docs/Model/AnchorType.md)
- [AnchorUseSchema](docs/Model/AnchorUseSchema.md)
- [AnnotationBehaviourDailyResponse](docs/Model/AnnotationBehaviourDailyResponse.md)
- [AnnotationBehaviourMetricResponse](docs/Model/AnnotationBehaviourMetricResponse.md)
- [AnnotationBehaviourResponse](docs/Model/AnnotationBehaviourResponse.md)
- [AnnotationBulkAction](docs/Model/AnnotationBulkAction.md)
- [AnnotationBulkRequest](docs/Model/AnnotationBulkRequest.md)
- [AnnotationBulkResponse](docs/Model/AnnotationBulkResponse.md)
- [AnnotationBulkSkippedResponse](docs/Model/AnnotationBulkSkippedResponse.md)
- [AnnotationCategory](docs/Model/AnnotationCategory.md)
- [AnnotationCheckpointResponse](docs/Model/AnnotationCheckpointResponse.md)
- [AnnotationCheckpointUpsertRequest](docs/Model/AnnotationCheckpointUpsertRequest.md)
- [AnnotationCloseRequest](docs/Model/AnnotationCloseRequest.md)
- [AnnotationClosureVerdict](docs/Model/AnnotationClosureVerdict.md)
- [AnnotationCreateRequest](docs/Model/AnnotationCreateRequest.md)
- [AnnotationDeleteRequest](docs/Model/AnnotationDeleteRequest.md)
- [AnnotationDetailResponse](docs/Model/AnnotationDetailResponse.md)
- [AnnotationEvaluationResponse](docs/Model/AnnotationEvaluationResponse.md)
- [AnnotationExpectationResponse](docs/Model/AnnotationExpectationResponse.md)
- [AnnotationExpectationUpsertRequest](docs/Model/AnnotationExpectationUpsertRequest.md)
- [AnnotationListResponse](docs/Model/AnnotationListResponse.md)
- [AnnotationMetricRegistryResponse](docs/Model/AnnotationMetricRegistryResponse.md)
- [AnnotationMetricResponse](docs/Model/AnnotationMetricResponse.md)
- [AnnotationOutcome](docs/Model/AnnotationOutcome.md)
- [AnnotationOverlayCheckpointResponse](docs/Model/AnnotationOverlayCheckpointResponse.md)
- [AnnotationOverlayItemResponse](docs/Model/AnnotationOverlayItemResponse.md)
- [AnnotationOverlayResponse](docs/Model/AnnotationOverlayResponse.md)
- [AnnotationOverviewResponse](docs/Model/AnnotationOverviewResponse.md)
- [AnnotationProgressCheckpointResponse](docs/Model/AnnotationProgressCheckpointResponse.md)
- [AnnotationProgressDailyPointResponse](docs/Model/AnnotationProgressDailyPointResponse.md)
- [AnnotationProgressProjectionResponse](docs/Model/AnnotationProgressProjectionResponse.md)
- [AnnotationProgressResponse](docs/Model/AnnotationProgressResponse.md)
- [AnnotationProgressRowResponse](docs/Model/AnnotationProgressRowResponse.md)
- [AnnotationRef](docs/Model/AnnotationRef.md)
- [AnnotationReportDailyPointResponse](docs/Model/AnnotationReportDailyPointResponse.md)
- [AnnotationReportLedgerResponse](docs/Model/AnnotationReportLedgerResponse.md)
- [AnnotationReportLedgerRowResponse](docs/Model/AnnotationReportLedgerRowResponse.md)
- [AnnotationReportRollupBucketResponse](docs/Model/AnnotationReportRollupBucketResponse.md)
- [AnnotationReportRollupsResponse](docs/Model/AnnotationReportRollupsResponse.md)
- [AnnotationReportSummaryResponse](docs/Model/AnnotationReportSummaryResponse.md)
- [AnnotationResolveRequest](docs/Model/AnnotationResolveRequest.md)
- [AnnotationResult](docs/Model/AnnotationResult.md)
- [AnnotationScopeType](docs/Model/AnnotationScopeType.md)
- [AnnotationSort](docs/Model/AnnotationSort.md)
- [AnnotationSparklineDailyPointResponse](docs/Model/AnnotationSparklineDailyPointResponse.md)
- [AnnotationSparklineItemResponse](docs/Model/AnnotationSparklineItemResponse.md)
- [AnnotationSparklinesResponse](docs/Model/AnnotationSparklinesResponse.md)
- [AnnotationStatus](docs/Model/AnnotationStatus.md)
- [AnnotationSummaryResponse](docs/Model/AnnotationSummaryResponse.md)
- [AnnotationUpdateRequest](docs/Model/AnnotationUpdateRequest.md)
- [AnomaliesInsight](docs/Model/AnomaliesInsight.md)
- [AnomalyIncident](docs/Model/AnomalyIncident.md)
- [AnomalyPoint](docs/Model/AnomalyPoint.md)
- [ApiKeyBulkDeleteRequest](docs/Model/ApiKeyBulkDeleteRequest.md)
- [ApiKeyBulkUpdateItem](docs/Model/ApiKeyBulkUpdateItem.md)
- [ApiKeyBulkUpdateRequest](docs/Model/ApiKeyBulkUpdateRequest.md)
- [ApiKeyCreateRequest](docs/Model/ApiKeyCreateRequest.md)
- [ApiKeyResponse](docs/Model/ApiKeyResponse.md)
- [ApiKeySearchRequest](docs/Model/ApiKeySearchRequest.md)
- [ApiKeyUpdateRequest](docs/Model/ApiKeyUpdateRequest.md)
- [AppDomainAmicitedAnchorSearchModelsSortOrder](docs/Model/AppDomainAmicitedAnchorSearchModelsSortOrder.md)
- [AppDomainAmicitedAnnotationMetricsRegistryMetricChannel](docs/Model/AppDomainAmicitedAnnotationMetricsRegistryMetricChannel.md)
- [AppDomainAmicitedAnnotationMetricsRegistryMetricUnit](docs/Model/AppDomainAmicitedAnnotationMetricsRegistryMetricUnit.md)
- [AppDomainAmicitedAnnotationsEnumsMetricChannel](docs/Model/AppDomainAmicitedAnnotationsEnumsMetricChannel.md)
- [AppDomainAmicitedAnnotationsEnumsMetricUnit](docs/Model/AppDomainAmicitedAnnotationsEnumsMetricUnit.md)
- [AppDomainAmicitedKeywordWarehouseModelsSortOrder](docs/Model/AppDomainAmicitedKeywordWarehouseModelsSortOrder.md)
- [AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend](docs/Model/AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend.md)
- [AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend](docs/Model/AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md)
- [AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema](docs/Model/AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.md)
- [AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema](docs/Model/AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema.md)
- [AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries](docs/Model/AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries.md)
- [AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries](docs/Model/AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries.md)
- [AppUrlInput](docs/Model/AppUrlInput.md)
- [AppUrlOutput](docs/Model/AppUrlOutput.md)
- [ApplyImprovedPromptRequest](docs/Model/ApplyImprovedPromptRequest.md)
- [ArticleExportFormat](docs/Model/ArticleExportFormat.md)
- [AsanaProjectResponse](docs/Model/AsanaProjectResponse.md)
- [AsanaTaskResponse](docs/Model/AsanaTaskResponse.md)
- [AsanaUserResponse](docs/Model/AsanaUserResponse.md)
- [AsanaWorkspaceResponse](docs/Model/AsanaWorkspaceResponse.md)
- [AspecRatio](docs/Model/AspecRatio.md)
- [AttributionRealityDayResponse](docs/Model/AttributionRealityDayResponse.md)
- [AttributionRealityResponse](docs/Model/AttributionRealityResponse.md)
- [Audience](docs/Model/Audience.md)
- [AuditErrorPagesOverviewResponse](docs/Model/AuditErrorPagesOverviewResponse.md)
- [AuditOverviewResponse](docs/Model/AuditOverviewResponse.md)
- [AuthorityFlowResponse](docs/Model/AuthorityFlowResponse.md)
- [AuthorityFlowRowSchema](docs/Model/AuthorityFlowRowSchema.md)
- [AuthorityScope](docs/Model/AuthorityScope.md)
- [AuthorityScopeFilter](docs/Model/AuthorityScopeFilter.md)
- [AuthoritySort](docs/Model/AuthoritySort.md)
- [AuthorityState](docs/Model/AuthorityState.md)
- [AutoRechargeSettingsRequest](docs/Model/AutoRechargeSettingsRequest.md)
- [AvailableModelsResponse](docs/Model/AvailableModelsResponse.md)
- [AvatarChip](docs/Model/AvatarChip.md)
- [AvgPositionsValue](docs/Model/AvgPositionsValue.md)
- [BacklinkBulkAction](docs/Model/BacklinkBulkAction.md)
- [BacklinkBulkActionRequest](docs/Model/BacklinkBulkActionRequest.md)
- [BacklinkBulkActionResponse](docs/Model/BacklinkBulkActionResponse.md)
- [BacklinkBulkCreateRequest](docs/Model/BacklinkBulkCreateRequest.md)
- [BacklinkBulkCreateResponse](docs/Model/BacklinkBulkCreateResponse.md)
- [BacklinkBulkFailureSchema](docs/Model/BacklinkBulkFailureSchema.md)
- [BacklinkChange](docs/Model/BacklinkChange.md)
- [BacklinkCheckSchema](docs/Model/BacklinkCheckSchema.md)
- [BacklinkChecksResponse](docs/Model/BacklinkChecksResponse.md)
- [BacklinkCreateRequest](docs/Model/BacklinkCreateRequest.md)
- [BacklinkDailyStatusResponse](docs/Model/BacklinkDailyStatusResponse.md)
- [BacklinkDayStatusSchema](docs/Model/BacklinkDayStatusSchema.md)
- [BacklinkFetchMethod](docs/Model/BacklinkFetchMethod.md)
- [BacklinkIdsResponse](docs/Model/BacklinkIdsResponse.md)
- [BacklinkIssue](docs/Model/BacklinkIssue.md)
- [BacklinkLinkTypeFilter](docs/Model/BacklinkLinkTypeFilter.md)
- [BacklinkListResponse](docs/Model/BacklinkListResponse.md)
- [BacklinkOrganicTimeseriesResponse](docs/Model/BacklinkOrganicTimeseriesResponse.md)
- [BacklinkSchema](docs/Model/BacklinkSchema.md)
- [BacklinkSort](docs/Model/BacklinkSort.md)
- [BacklinkSortOrder](docs/Model/BacklinkSortOrder.md)
- [BacklinkSourceKeywordSchema](docs/Model/BacklinkSourceKeywordSchema.md)
- [BacklinkSourceMetricsRefreshResponse](docs/Model/BacklinkSourceMetricsRefreshResponse.md)
- [BacklinkSourceMetricsResponse](docs/Model/BacklinkSourceMetricsResponse.md)
- [BacklinkSourceMetricsSummarySchema](docs/Model/BacklinkSourceMetricsSummarySchema.md)
- [BacklinkStatisticsDaySchema](docs/Model/BacklinkStatisticsDaySchema.md)
- [BacklinkStatisticsResponse](docs/Model/BacklinkStatisticsResponse.md)
- [BacklinkStatisticsSegmentSchema](docs/Model/BacklinkStatisticsSegmentSchema.md)
- [BacklinkStatisticsTotalsSchema](docs/Model/BacklinkStatisticsTotalsSchema.md)
- [BacklinkStatus](docs/Model/BacklinkStatus.md)
- [BacklinkStatusHistoryDaySchema](docs/Model/BacklinkStatusHistoryDaySchema.md)
- [BacklinkStatusHistoryResponse](docs/Model/BacklinkStatusHistoryResponse.md)
- [BacklinkSummarySchema](docs/Model/BacklinkSummarySchema.md)
- [BacklinkTrafficItemSchema](docs/Model/BacklinkTrafficItemSchema.md)
- [BacklinkTrafficPointSchema](docs/Model/BacklinkTrafficPointSchema.md)
- [BacklinkTrafficResponse](docs/Model/BacklinkTrafficResponse.md)
- [BacklinkTrafficTotalsItemSchema](docs/Model/BacklinkTrafficTotalsItemSchema.md)
- [BacklinkTrafficTotalsResponse](docs/Model/BacklinkTrafficTotalsResponse.md)
- [BacklinkUpdateRequest](docs/Model/BacklinkUpdateRequest.md)
- [BaseFoundationModel](docs/Model/BaseFoundationModel.md)
- [BaseModel](docs/Model/BaseModel.md)
- [BaselineValue](docs/Model/BaselineValue.md)
- [BatchImpactItemSchema](docs/Model/BatchImpactItemSchema.md)
- [BatchWindowResultSchema](docs/Model/BatchWindowResultSchema.md)
- [BatchWindowStatus](docs/Model/BatchWindowStatus.md)
- [BillingProvider](docs/Model/BillingProvider.md)
- [BingWMTBatchURLSubmissionRequest](docs/Model/BingWMTBatchURLSubmissionRequest.md)
- [BingWMTCrawlIssueResponse](docs/Model/BingWMTCrawlIssueResponse.md)
- [BingWMTCrawlIssuesResponse](docs/Model/BingWMTCrawlIssuesResponse.md)
- [BingWMTCrawlStatsItemResponse](docs/Model/BingWMTCrawlStatsItemResponse.md)
- [BingWMTCrawlStatsResponse](docs/Model/BingWMTCrawlStatsResponse.md)
- [BingWMTDailyMetricsResponse](docs/Model/BingWMTDailyMetricsResponse.md)
- [BingWMTGroupedResponse](docs/Model/BingWMTGroupedResponse.md)
- [BingWMTGroupedRowResponse](docs/Model/BingWMTGroupedRowResponse.md)
- [BingWMTMetricChangesResponse](docs/Model/BingWMTMetricChangesResponse.md)
- [BingWMTMetricsResponse](docs/Model/BingWMTMetricsResponse.md)
- [BingWMTOverviewResponse](docs/Model/BingWMTOverviewResponse.md)
- [BingWMTURLSubmissionQuotaResponse](docs/Model/BingWMTURLSubmissionQuotaResponse.md)
- [BingWMTURLSubmissionRequest](docs/Model/BingWMTURLSubmissionRequest.md)
- [BingWMTURLSubmissionResponse](docs/Model/BingWMTURLSubmissionResponse.md)
- [BoolChar](docs/Model/BoolChar.md)
- [BrandBookCompleteness](docs/Model/BrandBookCompleteness.md)
- [BrandBookLoadMode](docs/Model/BrandBookLoadMode.md)
- [BrandBookResponse](docs/Model/BrandBookResponse.md)
- [BrandBookSection](docs/Model/BrandBookSection.md)
- [BrandBookSectionCreateRequest](docs/Model/BrandBookSectionCreateRequest.md)
- [BrandBookSectionKind](docs/Model/BrandBookSectionKind.md)
- [BrandBookSectionSource](docs/Model/BrandBookSectionSource.md)
- [BrandBookSectionUpdateRequest](docs/Model/BrandBookSectionUpdateRequest.md)
- [BrandBookSectionVersion](docs/Model/BrandBookSectionVersion.md)
- [BrandBookSectionVersionSummary](docs/Model/BrandBookSectionVersionSummary.md)
- [BrandBookSkillResponse](docs/Model/BrandBookSkillResponse.md)
- [BrandBookSourceResponse](docs/Model/BrandBookSourceResponse.md)
- [BrandBookVersionsResponse](docs/Model/BrandBookVersionsResponse.md)
- [BrandCompetitorSchema](docs/Model/BrandCompetitorSchema.md)
- [BrandInsight](docs/Model/BrandInsight.md)
- [BrandOverrideAction](docs/Model/BrandOverrideAction.md)
- [BrandPoint](docs/Model/BrandPoint.md)
- [BrandPulse](docs/Model/BrandPulse.md)
- [BrandSegment](docs/Model/BrandSegment.md)
- [BrandingResponse](docs/Model/BrandingResponse.md)
- [BrandingUpdateRequest](docs/Model/BrandingUpdateRequest.md)
- [BrokenPageSchema](docs/Model/BrokenPageSchema.md)
- [BrokenPagesResponse](docs/Model/BrokenPagesResponse.md)
- [BuyerType](docs/Model/BuyerType.md)
- [CampaignBlock](docs/Model/CampaignBlock.md)
- [CampaignDiagnosticResponse](docs/Model/CampaignDiagnosticResponse.md)
- [CampaignDiagnosticsBoundaryResponse](docs/Model/CampaignDiagnosticsBoundaryResponse.md)
- [CampaignDiagnosticsCapabilityResponse](docs/Model/CampaignDiagnosticsCapabilityResponse.md)
- [CampaignDiagnosticsCountsResponse](docs/Model/CampaignDiagnosticsCountsResponse.md)
- [CampaignDiagnosticsMethodResponse](docs/Model/CampaignDiagnosticsMethodResponse.md)
- [CampaignDiagnosticsReachResponse](docs/Model/CampaignDiagnosticsReachResponse.md)
- [CampaignMatch](docs/Model/CampaignMatch.md)
- [CampaignRenderRequest](docs/Model/CampaignRenderRequest.md)
- [CampaignRenderResponse](docs/Model/CampaignRenderResponse.md)
- [CannibalizationDailyResponse](docs/Model/CannibalizationDailyResponse.md)
- [CannibalizationDateRangeResponse](docs/Model/CannibalizationDateRangeResponse.md)
- [CannibalizationDayCountResponse](docs/Model/CannibalizationDayCountResponse.md)
- [CannibalizationDetailResponse](docs/Model/CannibalizationDetailResponse.md)
- [CannibalizationQueriesResponse](docs/Model/CannibalizationQueriesResponse.md)
- [CannibalizationQueryResponse](docs/Model/CannibalizationQueryResponse.md)
- [CannibalizationQuerySummaryResponse](docs/Model/CannibalizationQuerySummaryResponse.md)
- [CannibalizationSort](docs/Model/CannibalizationSort.md)
- [CannibalizationStatus](docs/Model/CannibalizationStatus.md)
- [CannibalizationTrendResponse](docs/Model/CannibalizationTrendResponse.md)
- [CannibalizationUrlResponse](docs/Model/CannibalizationUrlResponse.md)
- [CanonicalDisagreesWithGoogleSchema](docs/Model/CanonicalDisagreesWithGoogleSchema.md)
- [CategoryType](docs/Model/CategoryType.md)
- [ChannelMetric](docs/Model/ChannelMetric.md)
- [ChannelResponseCurve](docs/Model/ChannelResponseCurve.md)
- [ChannelTestRequest](docs/Model/ChannelTestRequest.md)
- [ChannelTestResponse](docs/Model/ChannelTestResponse.md)
- [ChartSessionDurationResponse](docs/Model/ChartSessionDurationResponse.md)
- [ChartsFeedbackRequest](docs/Model/ChartsFeedbackRequest.md)
- [ChatGPTAdsAdCreateRequest](docs/Model/ChatGPTAdsAdCreateRequest.md)
- [ChatGPTAdsAdGroupCreateRequest](docs/Model/ChatGPTAdsAdGroupCreateRequest.md)
- [ChatGPTAdsAdGroupUpdateRequest](docs/Model/ChatGPTAdsAdGroupUpdateRequest.md)
- [ChatGPTAdsAdPreviewResponse](docs/Model/ChatGPTAdsAdPreviewResponse.md)
- [ChatGPTAdsAdUpdateRequest](docs/Model/ChatGPTAdsAdUpdateRequest.md)
- [ChatGPTAdsApiKeyCreateRequest](docs/Model/ChatGPTAdsApiKeyCreateRequest.md)
- [ChatGPTAdsBulkJobRequest](docs/Model/ChatGPTAdsBulkJobRequest.md)
- [ChatGPTAdsBulkOperation](docs/Model/ChatGPTAdsBulkOperation.md)
- [ChatGPTAdsCampaignCreateRequest](docs/Model/ChatGPTAdsCampaignCreateRequest.md)
- [ChatGPTAdsCampaignUpdateRequest](docs/Model/ChatGPTAdsCampaignUpdateRequest.md)
- [ChatGPTAdsCampaignsResponse](docs/Model/ChatGPTAdsCampaignsResponse.md)
- [ChatGPTAdsConnectionResponse](docs/Model/ChatGPTAdsConnectionResponse.md)
- [ChatGPTAdsContextHintsRequest](docs/Model/ChatGPTAdsContextHintsRequest.md)
- [ChatGPTAdsConversionEventsRequest](docs/Model/ChatGPTAdsConversionEventsRequest.md)
- [ChatGPTAdsConversionInsightsRequest](docs/Model/ChatGPTAdsConversionInsightsRequest.md)
- [ChatGPTAdsConversionInsightsResponse](docs/Model/ChatGPTAdsConversionInsightsResponse.md)
- [ChatGPTAdsCustomAudienceBidMultiplier](docs/Model/ChatGPTAdsCustomAudienceBidMultiplier.md)
- [ChatGPTAdsCustomAudienceCreateRequest](docs/Model/ChatGPTAdsCustomAudienceCreateRequest.md)
- [ChatGPTAdsCustomAudienceMembersRequest](docs/Model/ChatGPTAdsCustomAudienceMembersRequest.md)
- [ChatGPTAdsCustomAudienceMergeRequest](docs/Model/ChatGPTAdsCustomAudienceMergeRequest.md)
- [ChatGPTAdsCustomAudienceOperationResponse](docs/Model/ChatGPTAdsCustomAudienceOperationResponse.md)
- [ChatGPTAdsCustomAudienceReplaceRequest](docs/Model/ChatGPTAdsCustomAudienceReplaceRequest.md)
- [ChatGPTAdsCustomAudienceResponse](docs/Model/ChatGPTAdsCustomAudienceResponse.md)
- [ChatGPTAdsCustomAudienceUploadResponse](docs/Model/ChatGPTAdsCustomAudienceUploadResponse.md)
- [ChatGPTAdsCustomAudiencesResponse](docs/Model/ChatGPTAdsCustomAudiencesResponse.md)
- [ChatGPTAdsEntitiesResponse](docs/Model/ChatGPTAdsEntitiesResponse.md)
- [ChatGPTAdsEventSettingCreateRequest](docs/Model/ChatGPTAdsEventSettingCreateRequest.md)
- [ChatGPTAdsFeedProductsUpdateRequest](docs/Model/ChatGPTAdsFeedProductsUpdateRequest.md)
- [ChatGPTAdsHintSuggestion](docs/Model/ChatGPTAdsHintSuggestion.md)
- [ChatGPTAdsHintSuggestionsResponse](docs/Model/ChatGPTAdsHintSuggestionsResponse.md)
- [ChatGPTAdsInsightsRequest](docs/Model/ChatGPTAdsInsightsRequest.md)
- [ChatGPTAdsInsightsResponse](docs/Model/ChatGPTAdsInsightsResponse.md)
- [ChatGPTAdsPixelCreateRequest](docs/Model/ChatGPTAdsPixelCreateRequest.md)
- [ChatGPTAdsProductFilter](docs/Model/ChatGPTAdsProductFilter.md)
- [ChatGPTAdsProductSet](docs/Model/ChatGPTAdsProductSet.md)
- [ChatGPTAdsStatusRequest](docs/Model/ChatGPTAdsStatusRequest.md)
- [ChatStartResponse](docs/Model/ChatStartResponse.md)
- [ChatbotBulkDeleteRequest](docs/Model/ChatbotBulkDeleteRequest.md)
- [ChatbotBulkUpdateItem](docs/Model/ChatbotBulkUpdateItem.md)
- [ChatbotBulkUpdateRequest](docs/Model/ChatbotBulkUpdateRequest.md)
- [ChatbotCreateRequest](docs/Model/ChatbotCreateRequest.md)
- [ChatbotEmbedResponse](docs/Model/ChatbotEmbedResponse.md)
- [ChatbotId](docs/Model/ChatbotId.md)
- [ChatbotName](docs/Model/ChatbotName.md)
- [ChatbotResponse](docs/Model/ChatbotResponse.md)
- [ChatbotSearchRequest](docs/Model/ChatbotSearchRequest.md)
- [ChatbotStatus](docs/Model/ChatbotStatus.md)
- [ChatbotUpdateRequest](docs/Model/ChatbotUpdateRequest.md)
- [CheckpointStatus](docs/Model/CheckpointStatus.md)
- [CitationAnalysisResponse](docs/Model/CitationAnalysisResponse.md)
- [CitationReportListResponse](docs/Model/CitationReportListResponse.md)
- [CitationReportSummary](docs/Model/CitationReportSummary.md)
- [CitationSegment](docs/Model/CitationSegment.md)
- [CitedProspectSchema](docs/Model/CitedProspectSchema.md)
- [CitedProspectsResponse](docs/Model/CitedProspectsResponse.md)
- [ClarityCoverageResponse](docs/Model/ClarityCoverageResponse.md)
- [ClarityPageResponse](docs/Model/ClarityPageResponse.md)
- [ClaritySegmentResponse](docs/Model/ClaritySegmentResponse.md)
- [ClaritySignalResponse](docs/Model/ClaritySignalResponse.md)
- [ClaritySummaryResponse](docs/Model/ClaritySummaryResponse.md)
- [ClarityTrendPointResponse](docs/Model/ClarityTrendPointResponse.md)
- [ClickUpSpaceResponse](docs/Model/ClickUpSpaceResponse.md)
- [ClickUpWorkspaceResponse](docs/Model/ClickUpWorkspaceResponse.md)
- [ClientErrorReport](docs/Model/ClientErrorReport.md)
- [CmsConnectionResponse](docs/Model/CmsConnectionResponse.md)
- [CmsContentCreateRequest](docs/Model/CmsContentCreateRequest.md)
- [CmsContentGetRequest](docs/Model/CmsContentGetRequest.md)
- [CmsContentListRequest](docs/Model/CmsContentListRequest.md)
- [CmsContentPageResponse](docs/Model/CmsContentPageResponse.md)
- [CmsContentResponse](docs/Model/CmsContentResponse.md)
- [CmsPostTypeResponse](docs/Model/CmsPostTypeResponse.md)
- [CmsSourceUpdateRequest](docs/Model/CmsSourceUpdateRequest.md)
- [CmsTaxonomyTermResponse](docs/Model/CmsTaxonomyTermResponse.md)
- [CmsTaxonomyTermsRequest](docs/Model/CmsTaxonomyTermsRequest.md)
- [CmsWriteResponse](docs/Model/CmsWriteResponse.md)
- [CommerceManifestDetailSchema](docs/Model/CommerceManifestDetailSchema.md)
- [CommerceProtocolSchema](docs/Model/CommerceProtocolSchema.md)
- [CommonCrawlFootprintPointSchema](docs/Model/CommonCrawlFootprintPointSchema.md)
- [CommonCrawlHistoryEntrySchema](docs/Model/CommonCrawlHistoryEntrySchema.md)
- [CommonCrawlIndexSchema](docs/Model/CommonCrawlIndexSchema.md)
- [CommonCrawlLatestSchema](docs/Model/CommonCrawlLatestSchema.md)
- [CommonCrawlReachabilitySchema](docs/Model/CommonCrawlReachabilitySchema.md)
- [CommonCrawlSchema](docs/Model/CommonCrawlSchema.md)
- [CommunityImageGenerationsResponse](docs/Model/CommunityImageGenerationsResponse.md)
- [CompareCoverageRowSchema](docs/Model/CompareCoverageRowSchema.md)
- [CompareUrlRequest](docs/Model/CompareUrlRequest.md)
- [CompareUrlResponse](docs/Model/CompareUrlResponse.md)
- [ComparisonResponseAdsetEfficiencyItemResponse](docs/Model/ComparisonResponseAdsetEfficiencyItemResponse.md)
- [ComparisonResponseAttributionRealityDayResponse](docs/Model/ComparisonResponseAttributionRealityDayResponse.md)
- [ComparisonResponseDaypartingDayOfMonthResponse](docs/Model/ComparisonResponseDaypartingDayOfMonthResponse.md)
- [ComparisonResponseDaypartingHourResponse](docs/Model/ComparisonResponseDaypartingHourResponse.md)
- [ComparisonResponseDictStrUnionIntFloatNoneType](docs/Model/ComparisonResponseDictStrUnionIntFloatNoneType.md)
- [ComparisonResponseLinkedInPerformanceDayResponse](docs/Model/ComparisonResponseLinkedInPerformanceDayResponse.md)
- [ComparisonResponseMetaPerformanceDayResponse](docs/Model/ComparisonResponseMetaPerformanceDayResponse.md)
- [ComparisonResponseProfitTrueDayResponse](docs/Model/ComparisonResponseProfitTrueDayResponse.md)
- [ComparisonResponseSaturationDayResponse](docs/Model/ComparisonResponseSaturationDayResponse.md)
- [CompetitorBacklinkLookupSchema](docs/Model/CompetitorBacklinkLookupSchema.md)
- [CompetitorBacklinkLookupsResponse](docs/Model/CompetitorBacklinkLookupsResponse.md)
- [CompetitorBacklinkSummarySchema](docs/Model/CompetitorBacklinkSummarySchema.md)
- [CompetitorBacklinksResponse](docs/Model/CompetitorBacklinksResponse.md)
- [CompetitorGapPagesResponse](docs/Model/CompetitorGapPagesResponse.md)
- [CompetitorGapResponse](docs/Model/CompetitorGapResponse.md)
- [CompetitorGapRowSchema](docs/Model/CompetitorGapRowSchema.md)
- [CompetitorLinkSchema](docs/Model/CompetitorLinkSchema.md)
- [CompetitorMentionSchema](docs/Model/CompetitorMentionSchema.md)
- [CompetitorReferringSiteSchema](docs/Model/CompetitorReferringSiteSchema.md)
- [CompetitorStructureGapSchema](docs/Model/CompetitorStructureGapSchema.md)
- [CompetitorStructureHostSchema](docs/Model/CompetitorStructureHostSchema.md)
- [CompetitorVelocityHostSchema](docs/Model/CompetitorVelocityHostSchema.md)
- [CompetitorVelocitySectionSchema](docs/Model/CompetitorVelocitySectionSchema.md)
- [CompetitorVocabularyHostSchema](docs/Model/CompetitorVocabularyHostSchema.md)
- [CompetitorVocabularyTermHostSchema](docs/Model/CompetitorVocabularyTermHostSchema.md)
- [CompetitorVocabularyTermSchema](docs/Model/CompetitorVocabularyTermSchema.md)
- [CompleteOnboardingRequest](docs/Model/CompleteOnboardingRequest.md)
- [Completed](docs/Model/Completed.md)
- [ComponentAvailability](docs/Model/ComponentAvailability.md)
- [ComponentValidateRequest](docs/Model/ComponentValidateRequest.md)
- [ComponentValidationError](docs/Model/ComponentValidationError.md)
- [ComponentValidationResponse](docs/Model/ComponentValidationResponse.md)
- [ConfluencePageResponse](docs/Model/ConfluencePageResponse.md)
- [ConfluencePagesResponse](docs/Model/ConfluencePagesResponse.md)
- [ConfluenceSpaceResponse](docs/Model/ConfluenceSpaceResponse.md)
- [ConfluenceSpacesResponse](docs/Model/ConfluenceSpacesResponse.md)
- [ContactListAudienceRequest](docs/Model/ContactListAudienceRequest.md)
- [ContactListImportRequest](docs/Model/ContactListImportRequest.md)
- [ContactListImportResponse](docs/Model/ContactListImportResponse.md)
- [ContactListResponse](docs/Model/ContactListResponse.md)
- [ContentBriefOutlineSchema](docs/Model/ContentBriefOutlineSchema.md)
- [ContentBriefQuestionSchema](docs/Model/ContentBriefQuestionSchema.md)
- [ContentBriefSchema](docs/Model/ContentBriefSchema.md)
- [ContentBriefSectionSchema](docs/Model/ContentBriefSectionSchema.md)
- [ContentBriefSnippetSchema](docs/Model/ContentBriefSnippetSchema.md)
- [ContentBriefSnippetsSchema](docs/Model/ContentBriefSnippetsSchema.md)
- [ContentBriefSpecRowSchema](docs/Model/ContentBriefSpecRowSchema.md)
- [ContentBriefTermSchema](docs/Model/ContentBriefTermSchema.md)
- [ContentChangeSort](docs/Model/ContentChangeSort.md)
- [ContentChangeType](docs/Model/ContentChangeType.md)
- [ContentKeywordPagePairSort](docs/Model/ContentKeywordPagePairSort.md)
- [ContentScoreAiCitationSchema](docs/Model/ContentScoreAiCitationSchema.md)
- [ContentScoreCompetitorSchema](docs/Model/ContentScoreCompetitorSchema.md)
- [ContentScoreExportFormat](docs/Model/ContentScoreExportFormat.md)
- [ContentScoreFixSchema](docs/Model/ContentScoreFixSchema.md)
- [ContentScorePageSchema](docs/Model/ContentScorePageSchema.md)
- [ContentScoreRankingEvidenceSchema](docs/Model/ContentScoreRankingEvidenceSchema.md)
- [ContentScoreRankingProbabilitiesSchema](docs/Model/ContentScoreRankingProbabilitiesSchema.md)
- [ContentScoreRankingRangesSchema](docs/Model/ContentScoreRankingRangesSchema.md)
- [ContentScoreRequest](docs/Model/ContentScoreRequest.md)
- [ContentScoreResultSchema](docs/Model/ContentScoreResultSchema.md)
- [ContentScoreSchema](docs/Model/ContentScoreSchema.md)
- [ContentScoreSignalComparisonSchema](docs/Model/ContentScoreSignalComparisonSchema.md)
- [ContentScoreSignalRowSchema](docs/Model/ContentScoreSignalRowSchema.md)
- [ContentScoreSignalSourceSchema](docs/Model/ContentScoreSignalSourceSchema.md)
- [ContentScoreSignalsResponse](docs/Model/ContentScoreSignalsResponse.md)
- [ContentScoreTargetsSchema](docs/Model/ContentScoreTargetsSchema.md)
- [ContentScoresResponse](docs/Model/ContentScoresResponse.md)
- [ContentUpdatePayload](docs/Model/ContentUpdatePayload.md)
- [ContestedUrlSchema](docs/Model/ContestedUrlSchema.md)
- [CoreWebVitalsOverviewResponse](docs/Model/CoreWebVitalsOverviewResponse.md)
- [CostRecurrence](docs/Model/CostRecurrence.md)
- [CostSource](docs/Model/CostSource.md)
- [CountryHourItem](docs/Model/CountryHourItem.md)
- [CoverageRowSchema](docs/Model/CoverageRowSchema.md)
- [CoverageThresholdsResponse](docs/Model/CoverageThresholdsResponse.md)
- [CreatedAtFilter](docs/Model/CreatedAtFilter.md)
- [CredibleInterval](docs/Model/CredibleInterval.md)
- [CreditAlertSettingsRequest](docs/Model/CreditAlertSettingsRequest.md)
- [CreditBalanceResponse](docs/Model/CreditBalanceResponse.md)
- [CreditDailyChartDataRow](docs/Model/CreditDailyChartDataRow.md)
- [CreditDailyChartRequest](docs/Model/CreditDailyChartRequest.md)
- [CreditDailyChartResponse](docs/Model/CreditDailyChartResponse.md)
- [CreditDailyFlowChartDataRow](docs/Model/CreditDailyFlowChartDataRow.md)
- [CreditDailyFlowChartResponse](docs/Model/CreditDailyFlowChartResponse.md)
- [CreditDailyTransactionResponse](docs/Model/CreditDailyTransactionResponse.md)
- [CreditDailyTransactionSearchRequest](docs/Model/CreditDailyTransactionSearchRequest.md)
- [CreditSettingsResponse](docs/Model/CreditSettingsResponse.md)
- [CreditTransactionResponse](docs/Model/CreditTransactionResponse.md)
- [CreditTransactionSearchRequest](docs/Model/CreditTransactionSearchRequest.md)
- [CreditsFilter](docs/Model/CreditsFilter.md)
- [CruxDashboardSummaryResponse](docs/Model/CruxDashboardSummaryResponse.md)
- [CruxHistoryResponse](docs/Model/CruxHistoryResponse.md)
- [CruxHomepageMetrics](docs/Model/CruxHomepageMetrics.md)
- [CruxHomepageSummary](docs/Model/CruxHomepageSummary.md)
- [CruxImportStatusResponse](docs/Model/CruxImportStatusResponse.md)
- [CruxImportTriggerResponse](docs/Model/CruxImportTriggerResponse.md)
- [CruxPerformanceImpactResponse](docs/Model/CruxPerformanceImpactResponse.md)
- [CruxPromptRow](docs/Model/CruxPromptRow.md)
- [CruxUrlWebVitals](docs/Model/CruxUrlWebVitals.md)
- [CruxUrlWebVitalsResponse](docs/Model/CruxUrlWebVitalsResponse.md)
- [CtrCurveGrain](docs/Model/CtrCurveGrain.md)
- [CtrCurveLevel](docs/Model/CtrCurveLevel.md)
- [CtrGapAltitude](docs/Model/CtrGapAltitude.md)
- [CtrGapSort](docs/Model/CtrGapSort.md)
- [CurrencyCode](docs/Model/CurrencyCode.md)
- [CurrencyValueResponse](docs/Model/CurrencyValueResponse.md)
- [CustomCostType](docs/Model/CustomCostType.md)
- [CustomModelBulkDeleteRequest](docs/Model/CustomModelBulkDeleteRequest.md)
- [CustomModelCompatibility](docs/Model/CustomModelCompatibility.md)
- [CustomModelCreateRequest](docs/Model/CustomModelCreateRequest.md)
- [CustomModelFamily](docs/Model/CustomModelFamily.md)
- [CustomModelProvider](docs/Model/CustomModelProvider.md)
- [CustomModelResponse](docs/Model/CustomModelResponse.md)
- [CustomModelSearchRequest](docs/Model/CustomModelSearchRequest.md)
- [CustomModelUpdateRequest](docs/Model/CustomModelUpdateRequest.md)
- [CustomerDataRequestPayload](docs/Model/CustomerDataRequestPayload.md)
- [CustomerRedactPayload](docs/Model/CustomerRedactPayload.md)
- [DailyValueResponse](docs/Model/DailyValueResponse.md)
- [DashboardPageView](docs/Model/DashboardPageView.md)
- [DashboardUIEvent](docs/Model/DashboardUIEvent.md)
- [DashboardUsageRequest](docs/Model/DashboardUsageRequest.md)
- [DashboardUsageRequestEventsInner](docs/Model/DashboardUsageRequestEventsInner.md)
- [DashboardUsageResponse](docs/Model/DashboardUsageResponse.md)
- [Data](docs/Model/Data.md)
- [DaypartingDayOfMonthResponse](docs/Model/DaypartingDayOfMonthResponse.md)
- [DaypartingHourResponse](docs/Model/DaypartingHourResponse.md)
- [DaypartingResponse](docs/Model/DaypartingResponse.md)
- [DaypartingWeekdayHourResponse](docs/Model/DaypartingWeekdayHourResponse.md)
- [DecayAltitude](docs/Model/DecayAltitude.md)
- [DecayDirection](docs/Model/DecayDirection.md)
- [DecaySort](docs/Model/DecaySort.md)
- [DecayVerdict](docs/Model/DecayVerdict.md)
- [DecayWarning](docs/Model/DecayWarning.md)
- [DeleteNodeRequest](docs/Model/DeleteNodeRequest.md)
- [DeliveryDailyCountResponse](docs/Model/DeliveryDailyCountResponse.md)
- [DeliveryHistoryResponse](docs/Model/DeliveryHistoryResponse.md)
- [DeltaAbsolute](docs/Model/DeltaAbsolute.md)
- [DeltaPercent](docs/Model/DeltaPercent.md)
- [DemandCellItem](docs/Model/DemandCellItem.md)
- [DemandInsight](docs/Model/DemandInsight.md)
- [DemandKeywordSort](docs/Model/DemandKeywordSort.md)
- [DemandStatus](docs/Model/DemandStatus.md)
- [DesktopUsageEventRequest](docs/Model/DesktopUsageEventRequest.md)
- [DesktopUsageEventResponse](docs/Model/DesktopUsageEventResponse.md)
- [DetrendReference](docs/Model/DetrendReference.md)
- [DirectoryTreeSort](docs/Model/DirectoryTreeSort.md)
- [DistanceToCitationSchema](docs/Model/DistanceToCitationSchema.md)
- [DocumentBulkDeleteRequest](docs/Model/DocumentBulkDeleteRequest.md)
- [DocumentBulkUpdateItem](docs/Model/DocumentBulkUpdateItem.md)
- [DocumentBulkUpdateRequest](docs/Model/DocumentBulkUpdateRequest.md)
- [DocumentCategoryBulkDeleteRequest](docs/Model/DocumentCategoryBulkDeleteRequest.md)
- [DocumentCategoryCreateRequest](docs/Model/DocumentCategoryCreateRequest.md)
- [DocumentCategoryResponse](docs/Model/DocumentCategoryResponse.md)
- [DocumentCategorySearchRequest](docs/Model/DocumentCategorySearchRequest.md)
- [DocumentCategoryUpdateRequest](docs/Model/DocumentCategoryUpdateRequest.md)
- [DocumentContent](docs/Model/DocumentContent.md)
- [DocumentContentResponse](docs/Model/DocumentContentResponse.md)
- [DocumentResponse](docs/Model/DocumentResponse.md)
- [DocumentSearchRequest](docs/Model/DocumentSearchRequest.md)
- [DocumentSimilarityRequest](docs/Model/DocumentSimilarityRequest.md)
- [DocumentSimilarityTaskRequest](docs/Model/DocumentSimilarityTaskRequest.md)
- [DocumentStatus](docs/Model/DocumentStatus.md)
- [DocumentType](docs/Model/DocumentType.md)
- [DocumentUpdateRequest](docs/Model/DocumentUpdateRequest.md)
- [DomainProfileSchema](docs/Model/DomainProfileSchema.md)
- [DomainRegistrationSchema](docs/Model/DomainRegistrationSchema.md)
- [DomainSemanticMapMeta](docs/Model/DomainSemanticMapMeta.md)
- [DomainSemanticMapResponse](docs/Model/DomainSemanticMapResponse.md)
- [DomainSemanticMapStatusResponse](docs/Model/DomainSemanticMapStatusResponse.md)
- [DomainSemanticPoint](docs/Model/DomainSemanticPoint.md)
- [DomainSemanticPointType](docs/Model/DomainSemanticPointType.md)
- [DriftyHeaderSchema](docs/Model/DriftyHeaderSchema.md)
- [DriverSuccessResponse](docs/Model/DriverSuccessResponse.md)
- [DriverType](docs/Model/DriverType.md)
- [DuplicateXDefaultSchema](docs/Model/DuplicateXDefaultSchema.md)
- [DurationFilter](docs/Model/DurationFilter.md)
- [EmailMode](docs/Model/EmailMode.md)
- [EmailPreviewResponse](docs/Model/EmailPreviewResponse.md)
- [EndDate](docs/Model/EndDate.md)
- [ErrorMessage](docs/Model/ErrorMessage.md)
- [EscalatedFilter](docs/Model/EscalatedFilter.md)
- [EshopPlatform](docs/Model/EshopPlatform.md)
- [EshopRevenueOverviewResponse](docs/Model/EshopRevenueOverviewResponse.md)
- [EventImpact](docs/Model/EventImpact.md)
- [EventWindow](docs/Model/EventWindow.md)
- [EventsInsight](docs/Model/EventsInsight.md)
- [ExcludeTags](docs/Model/ExcludeTags.md)
- [ExpectationId](docs/Model/ExpectationId.md)
- [ExpectationOperator](docs/Model/ExpectationOperator.md)
- [ExpectationTargetType](docs/Model/ExpectationTargetType.md)
- [FTType](docs/Model/FTType.md)
- [FailedFaqItem](docs/Model/FailedFaqItem.md)
- [FanOutQuerySchema](docs/Model/FanOutQuerySchema.md)
- [FaqBulkDeleteRequest](docs/Model/FaqBulkDeleteRequest.md)
- [FaqBulkUpdateItem](docs/Model/FaqBulkUpdateItem.md)
- [FaqBulkUpdateRequest](docs/Model/FaqBulkUpdateRequest.md)
- [FaqCreateRequest](docs/Model/FaqCreateRequest.md)
- [FaqImportResponse](docs/Model/FaqImportResponse.md)
- [FaqResponse](docs/Model/FaqResponse.md)
- [FaqSearchRequest](docs/Model/FaqSearchRequest.md)
- [FaqStatus](docs/Model/FaqStatus.md)
- [FaqType](docs/Model/FaqType.md)
- [FaqUpdateRequest](docs/Model/FaqUpdateRequest.md)
- [FeedbackChartResponse](docs/Model/FeedbackChartResponse.md)
- [FileUploadResponse](docs/Model/FileUploadResponse.md)
- [FinalVerdict](docs/Model/FinalVerdict.md)
- [FlagSeverity](docs/Model/FlagSeverity.md)
- [FlowAssistantAIModel](docs/Model/FlowAssistantAIModel.md)
- [FlowAssistantAddComponentMetadata](docs/Model/FlowAssistantAddComponentMetadata.md)
- [FlowAssistantAddConnectionMetadata](docs/Model/FlowAssistantAddConnectionMetadata.md)
- [FlowAssistantCreateBlankFlowMetadata](docs/Model/FlowAssistantCreateBlankFlowMetadata.md)
- [FlowAssistantDeleteComponentMetadata](docs/Model/FlowAssistantDeleteComponentMetadata.md)
- [FlowAssistantDeleteConnectionMetadata](docs/Model/FlowAssistantDeleteConnectionMetadata.md)
- [FlowAssistantInvokeRequest](docs/Model/FlowAssistantInvokeRequest.md)
- [FlowAssistantSessionCreateRequest](docs/Model/FlowAssistantSessionCreateRequest.md)
- [FlowAssistantUpdateComponentMetadata](docs/Model/FlowAssistantUpdateComponentMetadata.md)
- [FlowBatchArtefactInfo](docs/Model/FlowBatchArtefactInfo.md)
- [FlowBatchColumnDefinition](docs/Model/FlowBatchColumnDefinition.md)
- [FlowBatchCsvExportRequest](docs/Model/FlowBatchCsvExportRequest.md)
- [FlowBatchExecuteRequest](docs/Model/FlowBatchExecuteRequest.md)
- [FlowBatchExportRequest](docs/Model/FlowBatchExportRequest.md)
- [FlowBatchFilteredExecuteRequest](docs/Model/FlowBatchFilteredExecuteRequest.md)
- [FlowBatchRowCreateRequest](docs/Model/FlowBatchRowCreateRequest.md)
- [FlowBatchRowResponse](docs/Model/FlowBatchRowResponse.md)
- [FlowBatchRowStatus](docs/Model/FlowBatchRowStatus.md)
- [FlowBatchRowUpdateRequest](docs/Model/FlowBatchRowUpdateRequest.md)
- [FlowBatchRowsBulkCreateRequest](docs/Model/FlowBatchRowsBulkCreateRequest.md)
- [FlowBatchRunCreateRequest](docs/Model/FlowBatchRunCreateRequest.md)
- [FlowBatchRunDetailResponse](docs/Model/FlowBatchRunDetailResponse.md)
- [FlowBatchRunResponse](docs/Model/FlowBatchRunResponse.md)
- [FlowBatchRunStatus](docs/Model/FlowBatchRunStatus.md)
- [FlowBatchRunUpdateRequest](docs/Model/FlowBatchRunUpdateRequest.md)
- [FlowBatchSearchRequest](docs/Model/FlowBatchSearchRequest.md)
- [FlowBatchStopAllResponse](docs/Model/FlowBatchStopAllResponse.md)
- [FlowBranch](docs/Model/FlowBranch.md)
- [FlowBulkCategoryUpdateItem](docs/Model/FlowBulkCategoryUpdateItem.md)
- [FlowBulkDeleteRequest](docs/Model/FlowBulkDeleteRequest.md)
- [FlowBulkUpdateRequest](docs/Model/FlowBulkUpdateRequest.md)
- [FlowCategoryCreateRequest](docs/Model/FlowCategoryCreateRequest.md)
- [FlowCategoryResponse](docs/Model/FlowCategoryResponse.md)
- [FlowCategorySearchRequest](docs/Model/FlowCategorySearchRequest.md)
- [FlowCommitRequest](docs/Model/FlowCommitRequest.md)
- [FlowCommitResponse](docs/Model/FlowCommitResponse.md)
- [FlowConfig](docs/Model/FlowConfig.md)
- [FlowCreate](docs/Model/FlowCreate.md)
- [FlowCreditUsage](docs/Model/FlowCreditUsage.md)
- [FlowCronCreateRequest](docs/Model/FlowCronCreateRequest.md)
- [FlowCronResponse](docs/Model/FlowCronResponse.md)
- [FlowCronSearchRequest](docs/Model/FlowCronSearchRequest.md)
- [FlowCronStatus](docs/Model/FlowCronStatus.md)
- [FlowCronUpdateRequest](docs/Model/FlowCronUpdateRequest.md)
- [FlowDetailResponse](docs/Model/FlowDetailResponse.md)
- [FlowEngineVersion](docs/Model/FlowEngineVersion.md)
- [FlowEventActionType](docs/Model/FlowEventActionType.md)
- [FlowEventsSearchRequest](docs/Model/FlowEventsSearchRequest.md)
- [FlowEventsSearchResponse](docs/Model/FlowEventsSearchResponse.md)
- [FlowHuntAccountsAudienceRequest](docs/Model/FlowHuntAccountsAudienceRequest.md)
- [FlowHuntProductSlug](docs/Model/FlowHuntProductSlug.md)
- [FlowId](docs/Model/FlowId.md)
- [FlowInvokeRequest](docs/Model/FlowInvokeRequest.md)
- [FlowInvokeResponse](docs/Model/FlowInvokeResponse.md)
- [FlowInvokeStatus](docs/Model/FlowInvokeStatus.md)
- [FlowInvokeSyncRequest](docs/Model/FlowInvokeSyncRequest.md)
- [FlowMessageFeedbackRequest](docs/Model/FlowMessageFeedbackRequest.md)
- [FlowMessageFeedbackResponse](docs/Model/FlowMessageFeedbackResponse.md)
- [FlowName](docs/Model/FlowName.md)
- [FlowNode](docs/Model/FlowNode.md)
- [FlowNodeData](docs/Model/FlowNodeData.md)
- [FlowPromptChange](docs/Model/FlowPromptChange.md)
- [FlowResponse](docs/Model/FlowResponse.md)
- [FlowSearchRequest](docs/Model/FlowSearchRequest.md)
- [FlowSessionAgentCotMetadata](docs/Model/FlowSessionAgentCotMetadata.md)
- [FlowSessionAgentInitializedMetadata](docs/Model/FlowSessionAgentInitializedMetadata.md)
- [FlowSessionArtefactContentResponse](docs/Model/FlowSessionArtefactContentResponse.md)
- [FlowSessionArtefactInfo](docs/Model/FlowSessionArtefactInfo.md)
- [FlowSessionArtefactsMetadata](docs/Model/FlowSessionArtefactsMetadata.md)
- [FlowSessionAttachmentMetadata](docs/Model/FlowSessionAttachmentMetadata.md)
- [FlowSessionBackRequest](docs/Model/FlowSessionBackRequest.md)
- [FlowSessionConversationAnchorMetadata](docs/Model/FlowSessionConversationAnchorMetadata.md)
- [FlowSessionCreateFromFlowRequest](docs/Model/FlowSessionCreateFromFlowRequest.md)
- [FlowSessionCreateRequest](docs/Model/FlowSessionCreateRequest.md)
- [FlowSessionEvaluateClientJsMetadata](docs/Model/FlowSessionEvaluateClientJsMetadata.md)
- [FlowSessionEvent](docs/Model/FlowSessionEvent.md)
- [FlowSessionExportColumn](docs/Model/FlowSessionExportColumn.md)
- [FlowSessionFileAccessRequiredMetadata](docs/Model/FlowSessionFileAccessRequiredMetadata.md)
- [FlowSessionHITLApprovalMetadata](docs/Model/FlowSessionHITLApprovalMetadata.md)
- [FlowSessionHookRequest](docs/Model/FlowSessionHookRequest.md)
- [FlowSessionHookWaitingMetadata](docs/Model/FlowSessionHookWaitingMetadata.md)
- [FlowSessionIntegrationMissingMetadata](docs/Model/FlowSessionIntegrationMissingMetadata.md)
- [FlowSessionInvocationResponse](docs/Model/FlowSessionInvocationResponse.md)
- [FlowSessionInvokeRequest](docs/Model/FlowSessionInvokeRequest.md)
- [FlowSessionLoadingMetadata](docs/Model/FlowSessionLoadingMetadata.md)
- [FlowSessionMCPAuthRequiredMetadata](docs/Model/FlowSessionMCPAuthRequiredMetadata.md)
- [FlowSessionMessageFeedbackMetadata](docs/Model/FlowSessionMessageFeedbackMetadata.md)
- [FlowSessionMessageMetadata](docs/Model/FlowSessionMessageMetadata.md)
- [FlowSessionResponse](docs/Model/FlowSessionResponse.md)
- [FlowSessionResumeHookRequest](docs/Model/FlowSessionResumeHookRequest.md)
- [FlowSessionSearchRequest](docs/Model/FlowSessionSearchRequest.md)
- [FlowSessionStatus](docs/Model/FlowSessionStatus.md)
- [FlowSessionSubagentPromptMetadata](docs/Model/FlowSessionSubagentPromptMetadata.md)
- [FlowSessionTaskResponseMetadata](docs/Model/FlowSessionTaskResponseMetadata.md)
- [FlowSessionTodoListMetadata](docs/Model/FlowSessionTodoListMetadata.md)
- [FlowSessionToolCallMetadata](docs/Model/FlowSessionToolCallMetadata.md)
- [FlowSessionV3FlowAssistantInitMetadata](docs/Model/FlowSessionV3FlowAssistantInitMetadata.md)
- [FlowSessionV3ToolCallEndMetadata](docs/Model/FlowSessionV3ToolCallEndMetadata.md)
- [FlowSessionV3ToolCallStartMetadata](docs/Model/FlowSessionV3ToolCallStartMetadata.md)
- [FlowSessionVariablesRequest](docs/Model/FlowSessionVariablesRequest.md)
- [FlowSessionVariablesResponse](docs/Model/FlowSessionVariablesResponse.md)
- [FlowSessionViewExportRequest](docs/Model/FlowSessionViewExportRequest.md)
- [FlowSessionViewResponse](docs/Model/FlowSessionViewResponse.md)
- [FlowSessionViewSearchRequest](docs/Model/FlowSessionViewSearchRequest.md)
- [FlowSessionViewUpdateRequest](docs/Model/FlowSessionViewUpdateRequest.md)
- [FlowTargetSchema](docs/Model/FlowTargetSchema.md)
- [FlowType](docs/Model/FlowType.md)
- [FlowUpdate](docs/Model/FlowUpdate.md)
- [FlowValidateRequest](docs/Model/FlowValidateRequest.md)
- [FlowValidationError](docs/Model/FlowValidationError.md)
- [FlowValidationResponse](docs/Model/FlowValidationResponse.md)
- [FlowVersionHistoryResponse](docs/Model/FlowVersionHistoryResponse.md)
- [FlowVersionPromptChangesResponse](docs/Model/FlowVersionPromptChangesResponse.md)
- [FreshnessChangesResponse](docs/Model/FreshnessChangesResponse.md)
- [FreshnessCoverageReasonsSchema](docs/Model/FreshnessCoverageReasonsSchema.md)
- [FreshnessDaySchema](docs/Model/FreshnessDaySchema.md)
- [FreshnessDirectoriesResponse](docs/Model/FreshnessDirectoriesResponse.md)
- [FreshnessDirectorySchema](docs/Model/FreshnessDirectorySchema.md)
- [FreshnessHostDirectoriesSchema](docs/Model/FreshnessHostDirectoriesSchema.md)
- [FreshnessHostSchema](docs/Model/FreshnessHostSchema.md)
- [FreshnessHostsResponse](docs/Model/FreshnessHostsResponse.md)
- [FreshnessOrganicPositionImpactResponse](docs/Model/FreshnessOrganicPositionImpactResponse.md)
- [FreshnessOrganicPositionPointSchema](docs/Model/FreshnessOrganicPositionPointSchema.md)
- [FreshnessPositionImpactResponse](docs/Model/FreshnessPositionImpactResponse.md)
- [FreshnessPositionPointSchema](docs/Model/FreshnessPositionPointSchema.md)
- [FreshnessRecheckResponse](docs/Model/FreshnessRecheckResponse.md)
- [FreshnessSensitivityEvidenceResponse](docs/Model/FreshnessSensitivityEvidenceResponse.md)
- [FreshnessTimelineResponse](docs/Model/FreshnessTimelineResponse.md)
- [FreshnessUrlEventSchema](docs/Model/FreshnessUrlEventSchema.md)
- [GSCAdvancedPageResponse](docs/Model/GSCAdvancedPageResponse.md)
- [GSCAdvancedPointResponse](docs/Model/GSCAdvancedPointResponse.md)
- [GSCAdvancedReportResponse](docs/Model/GSCAdvancedReportResponse.md)
- [GSCBatchIndexingRequest](docs/Model/GSCBatchIndexingRequest.md)
- [GSCBatchIndexingResponse](docs/Model/GSCBatchIndexingResponse.md)
- [GSCCountryDeviceRowResponse](docs/Model/GSCCountryDeviceRowResponse.md)
- [GSCCountryInsightResponse](docs/Model/GSCCountryInsightResponse.md)
- [GSCCountryInsightsResponse](docs/Model/GSCCountryInsightsResponse.md)
- [GSCCountryOrdersResponse](docs/Model/GSCCountryOrdersResponse.md)
- [GSCDailyMetricsResponse](docs/Model/GSCDailyMetricsResponse.md)
- [GSCGroupedResponse](docs/Model/GSCGroupedResponse.md)
- [GSCGroupedRowResponse](docs/Model/GSCGroupedRowResponse.md)
- [GSCIndexCoverageItemResponse](docs/Model/GSCIndexCoverageItemResponse.md)
- [GSCIndexCoverageResponse](docs/Model/GSCIndexCoverageResponse.md)
- [GSCIndexingItem](docs/Model/GSCIndexingItem.md)
- [GSCIndexingRequest](docs/Model/GSCIndexingRequest.md)
- [GSCMetricChangesResponse](docs/Model/GSCMetricChangesResponse.md)
- [GSCMetricsResponse](docs/Model/GSCMetricsResponse.md)
- [GSCOverviewResponse](docs/Model/GSCOverviewResponse.md)
- [GSCSetAutoIndexingRequest](docs/Model/GSCSetAutoIndexingRequest.md)
- [GSCSitemapRequest](docs/Model/GSCSitemapRequest.md)
- [GSCSitemapsResponse](docs/Model/GSCSitemapsResponse.md)
- [GSCSurface](docs/Model/GSCSurface.md)
- [GSCURLInspectionRequest](docs/Model/GSCURLInspectionRequest.md)
- [GapCompetitorSchema](docs/Model/GapCompetitorSchema.md)
- [GapLinkSchema](docs/Model/GapLinkSchema.md)
- [GapPageSchema](docs/Model/GapPageSchema.md)
- [GeneralMCPSubserverCapabilitiesResponse](docs/Model/GeneralMCPSubserverCapabilitiesResponse.md)
- [GeneralMCPSubserverResponse](docs/Model/GeneralMCPSubserverResponse.md)
- [GenerateAgentConfigRequest](docs/Model/GenerateAgentConfigRequest.md)
- [GenerateAgentConfigStartResponse](docs/Model/GenerateAgentConfigStartResponse.md)
- [GetNodeRequest](docs/Model/GetNodeRequest.md)
- [GitHubRepoResponse](docs/Model/GitHubRepoResponse.md)
- [GitHubReposResponse](docs/Model/GitHubReposResponse.md)
- [GitLabBranchResponse](docs/Model/GitLabBranchResponse.md)
- [GitLabBranchesResponse](docs/Model/GitLabBranchesResponse.md)
- [GitLabProjectResponse](docs/Model/GitLabProjectResponse.md)
- [GitLabProjectsResponse](docs/Model/GitLabProjectsResponse.md)
- [GoogleAllowedDirectoriesRequest](docs/Model/GoogleAllowedDirectoriesRequest.md)
- [GoogleAllowedDirectoriesResponse](docs/Model/GoogleAllowedDirectoriesResponse.md)
- [GoogleCalendarResponse](docs/Model/GoogleCalendarResponse.md)
- [GoogleCalendarsResponse](docs/Model/GoogleCalendarsResponse.md)
- [GoogleDriveFolderResponse](docs/Model/GoogleDriveFolderResponse.md)
- [GoogleDriveFoldersResponse](docs/Model/GoogleDriveFoldersResponse.md)
- [GooglePPCBreakdownPageResponse](docs/Model/GooglePPCBreakdownPageResponse.md)
- [GooglePPCBreakdownRowResponse](docs/Model/GooglePPCBreakdownRowResponse.md)
- [GooglePPCCampaignResponse](docs/Model/GooglePPCCampaignResponse.md)
- [GooglePPCCampaignsResponse](docs/Model/GooglePPCCampaignsResponse.md)
- [GooglePPCDailyMetricsResponse](docs/Model/GooglePPCDailyMetricsResponse.md)
- [GooglePPCGraphLinkResponse](docs/Model/GooglePPCGraphLinkResponse.md)
- [GooglePPCGraphNodeResponse](docs/Model/GooglePPCGraphNodeResponse.md)
- [GooglePPCKeywordGraphResponse](docs/Model/GooglePPCKeywordGraphResponse.md)
- [GooglePPCKeywordPageResponse](docs/Model/GooglePPCKeywordPageResponse.md)
- [GooglePPCKeywordResponse](docs/Model/GooglePPCKeywordResponse.md)
- [GooglePPCMetricsResponse](docs/Model/GooglePPCMetricsResponse.md)
- [GooglePPCOverviewResponse](docs/Model/GooglePPCOverviewResponse.md)
- [GooglePPCSearchTermPageResponse](docs/Model/GooglePPCSearchTermPageResponse.md)
- [GooglePPCSearchTermResponse](docs/Model/GooglePPCSearchTermResponse.md)
- [GooglePickerTokenResponse](docs/Model/GooglePickerTokenResponse.md)
- [GoogleSheetResponse](docs/Model/GoogleSheetResponse.md)
- [GoogleSheetsResponse](docs/Model/GoogleSheetsResponse.md)
- [GroupingPeriod](docs/Model/GroupingPeriod.md)
- [GscHourlyInsight](docs/Model/GscHourlyInsight.md)
- [HITLRespondRequest](docs/Model/HITLRespondRequest.md)
- [HTTPValidationError](docs/Model/HTTPValidationError.md)
- [HubSpotActorIdResponse](docs/Model/HubSpotActorIdResponse.md)
- [HubSpotActorsResponse](docs/Model/HubSpotActorsResponse.md)
- [HumanAgentSender](docs/Model/HumanAgentSender.md)
- [IdeaSort](docs/Model/IdeaSort.md)
- [ImageConvertRequest](docs/Model/ImageConvertRequest.md)
- [ImageInferenceRequest](docs/Model/ImageInferenceRequest.md)
- [ImageInferenceResponse](docs/Model/ImageInferenceResponse.md)
- [ImageInferenceResultResponse](docs/Model/ImageInferenceResultResponse.md)
- [ImageInferenceScheduleResponse](docs/Model/ImageInferenceScheduleResponse.md)
- [ImageInferenceScrollResponse](docs/Model/ImageInferenceScrollResponse.md)
- [ImageOptimizeRequest](docs/Model/ImageOptimizeRequest.md)
- [ImagePromptGenerationRequest](docs/Model/ImagePromptGenerationRequest.md)
- [ImagePromptResponse](docs/Model/ImagePromptResponse.md)
- [ImpactDailyPointSchema](docs/Model/ImpactDailyPointSchema.md)
- [ImpactDateWindowSchema](docs/Model/ImpactDateWindowSchema.md)
- [ImpactGeography](docs/Model/ImpactGeography.md)
- [ImpactMetricSchema](docs/Model/ImpactMetricSchema.md)
- [ImpactReason](docs/Model/ImpactReason.md)
- [ImpactStatus](docs/Model/ImpactStatus.md)
- [ImpactWindowKind](docs/Model/ImpactWindowKind.md)
- [ImportantEventCountriesResponse](docs/Model/ImportantEventCountriesResponse.md)
- [ImportantEventCountrySchema](docs/Model/ImportantEventCountrySchema.md)
- [ImportantEventImpactBatchResponse](docs/Model/ImportantEventImpactBatchResponse.md)
- [ImportantEventImpactMetricsResponse](docs/Model/ImportantEventImpactMetricsResponse.md)
- [ImportantEventImpactResponse](docs/Model/ImportantEventImpactResponse.md)
- [ImportantEventKind](docs/Model/ImportantEventKind.md)
- [ImportantEventSchema](docs/Model/ImportantEventSchema.md)
- [ImportantEventSource](docs/Model/ImportantEventSource.md)
- [ImportantEventsCoverageEntrySchema](docs/Model/ImportantEventsCoverageEntrySchema.md)
- [ImportantEventsCoverageStatus](docs/Model/ImportantEventsCoverageStatus.md)
- [ImportantEventsResponse](docs/Model/ImportantEventsResponse.md)
- [ImportedCategoryItem](docs/Model/ImportedCategoryItem.md)
- [ImprovePromptFromHistoryRequest](docs/Model/ImprovePromptFromHistoryRequest.md)
- [ImprovedPromptFromHistoryResponse](docs/Model/ImprovedPromptFromHistoryResponse.md)
- [InboxKind](docs/Model/InboxKind.md)
- [InboxStatus](docs/Model/InboxStatus.md)
- [InconclusiveReason](docs/Model/InconclusiveReason.md)
- [IndexBloatSort](docs/Model/IndexBloatSort.md)
- [IndexNowKeyFileResponse](docs/Model/IndexNowKeyFileResponse.md)
- [IndexNowScopedRequest](docs/Model/IndexNowScopedRequest.md)
- [IndexNowSetAutoSubmitRequest](docs/Model/IndexNowSetAutoSubmitRequest.md)
- [IndexNowSetKeyRequest](docs/Model/IndexNowSetKeyRequest.md)
- [IndexNowStatusResponse](docs/Model/IndexNowStatusResponse.md)
- [IndexNowSubmitRequest](docs/Model/IndexNowSubmitRequest.md)
- [IndexNowSubmitResponse](docs/Model/IndexNowSubmitResponse.md)
- [InferenceFileType](docs/Model/InferenceFileType.md)
- [InferenceFlowResponse](docs/Model/InferenceFlowResponse.md)
- [InferenceHistorySearchRequest](docs/Model/InferenceHistorySearchRequest.md)
- [InferenceHistorySearchRequestSearchAfterInner](docs/Model/InferenceHistorySearchRequestSearchAfterInner.md)
- [InferenceUserResponse](docs/Model/InferenceUserResponse.md)
- [InhouseAttachment](docs/Model/InhouseAttachment.md)
- [InitialIssueSeed](docs/Model/InitialIssueSeed.md)
- [InstagramDayResponse](docs/Model/InstagramDayResponse.md)
- [InstagramPeriodResponse](docs/Model/InstagramPeriodResponse.md)
- [InstagramProfileInformationResponse](docs/Model/InstagramProfileInformationResponse.md)
- [IntegrationCallbackCompleteRequest](docs/Model/IntegrationCallbackCompleteRequest.md)
- [IntegrationCategory](docs/Model/IntegrationCategory.md)
- [IntegrationDetailResponse](docs/Model/IntegrationDetailResponse.md)
- [IntegrationFlowResponse](docs/Model/IntegrationFlowResponse.md)
- [IntegrationGatewayResponse](docs/Model/IntegrationGatewayResponse.md)
- [IntegrationResponse](docs/Model/IntegrationResponse.md)
- [IntegrationSearchRequest](docs/Model/IntegrationSearchRequest.md)
- [IntegrationSlug](docs/Model/IntegrationSlug.md)
- [IntentHourItem](docs/Model/IntentHourItem.md)
- [IntentInsight](docs/Model/IntentInsight.md)
- [IntentTotal](docs/Model/IntentTotal.md)
- [InverseGapSort](docs/Model/InverseGapSort.md)
- [InvisibleWinnerSort](docs/Model/InvisibleWinnerSort.md)
- [IpaddressFilter](docs/Model/IpaddressFilter.md)
- [Issue](docs/Model/Issue.md)
- [Issue1](docs/Model/Issue1.md)
- [IssueEffort](docs/Model/IssueEffort.md)
- [IssueKind](docs/Model/IssueKind.md)
- [IssuePriority](docs/Model/IssuePriority.md)
- [IssueResolution](docs/Model/IssueResolution.md)
- [IssueScanAgent](docs/Model/IssueScanAgent.md)
- [IssueScanAgentAccess](docs/Model/IssueScanAgentAccess.md)
- [IssueScanBot](docs/Model/IssueScanBot.md)
- [IssueScanCheck](docs/Model/IssueScanCheck.md)
- [IssueScanCrux](docs/Model/IssueScanCrux.md)
- [IssueScanDiscover](docs/Model/IssueScanDiscover.md)
- [IssueScanGoogle](docs/Model/IssueScanGoogle.md)
- [IssueScanGoogleResult](docs/Model/IssueScanGoogleResult.md)
- [IssueScanLabPage](docs/Model/IssueScanLabPage.md)
- [IssueScanOrganicResult](docs/Model/IssueScanOrganicResult.md)
- [IssueScanPage](docs/Model/IssueScanPage.md)
- [IssueScanPages](docs/Model/IssueScanPages.md)
- [IssueScanPrompt](docs/Model/IssueScanPrompt.md)
- [IssueScanScore](docs/Model/IssueScanScore.md)
- [IssueScanScoreParts](docs/Model/IssueScanScoreParts.md)
- [IssueScanSpeed](docs/Model/IssueScanSpeed.md)
- [IssueStatus](docs/Model/IssueStatus.md)
- [JiraAssigneeResponse](docs/Model/JiraAssigneeResponse.md)
- [JiraAssigneesResponse](docs/Model/JiraAssigneesResponse.md)
- [JiraIssueResponse](docs/Model/JiraIssueResponse.md)
- [JiraIssuesResponse](docs/Model/JiraIssuesResponse.md)
- [JiraProjectResponse](docs/Model/JiraProjectResponse.md)
- [JiraProjectsResponse](docs/Model/JiraProjectsResponse.md)
- [JiraTransitionResponse](docs/Model/JiraTransitionResponse.md)
- [JiraTransitionsResponse](docs/Model/JiraTransitionsResponse.md)
- [JiraWebhookResponse](docs/Model/JiraWebhookResponse.md)
- [JiraWebhooksResponse](docs/Model/JiraWebhooksResponse.md)
- [KeywordIdeaRow](docs/Model/KeywordIdeaRow.md)
- [KeywordIdeasPage](docs/Model/KeywordIdeasPage.md)
- [KeywordIdeasRequest](docs/Model/KeywordIdeasRequest.md)
- [KeywordListAddRequest](docs/Model/KeywordListAddRequest.md)
- [KeywordListCreateRequest](docs/Model/KeywordListCreateRequest.md)
- [KeywordListDetailResponse](docs/Model/KeywordListDetailResponse.md)
- [KeywordListRemoveRequest](docs/Model/KeywordListRemoveRequest.md)
- [KeywordListSummaryResponse](docs/Model/KeywordListSummaryResponse.md)
- [KeywordListUpdateRequest](docs/Model/KeywordListUpdateRequest.md)
- [KeywordListsResponse](docs/Model/KeywordListsResponse.md)
- [KeywordMonthlySearch](docs/Model/KeywordMonthlySearch.md)
- [KeywordPagePairSort](docs/Model/KeywordPagePairSort.md)
- [KeywordResearchHistoryResponse](docs/Model/KeywordResearchHistoryResponse.md)
- [KeywordResearchResultResponse](docs/Model/KeywordResearchResultResponse.md)
- [KeywordResearchRow](docs/Model/KeywordResearchRow.md)
- [KeywordResearchSearchRequest](docs/Model/KeywordResearchSearchRequest.md)
- [KeywordResearchSearchSummaryResponse](docs/Model/KeywordResearchSearchSummaryResponse.md)
- [KeywordResearchSource](docs/Model/KeywordResearchSource.md)
- [KeywordRevenueInsight](docs/Model/KeywordRevenueInsight.md)
- [KeywordRevenueItem](docs/Model/KeywordRevenueItem.md)
- [KeywordSeedSuggestions](docs/Model/KeywordSeedSuggestions.md)
- [KeywordSeedSuggestionsRequest](docs/Model/KeywordSeedSuggestionsRequest.md)
- [LagBucketItem](docs/Model/LagBucketItem.md)
- [LangfuseRequest](docs/Model/LangfuseRequest.md)
- [LastMessageAtFilter](docs/Model/LastMessageAtFilter.md)
- [LighthouseAudit](docs/Model/LighthouseAudit.md)
- [LighthouseAuditEvidenceInnerValue](docs/Model/LighthouseAuditEvidenceInnerValue.md)
- [LighthouseCategoryScores](docs/Model/LighthouseCategoryScores.md)
- [LighthouseFieldData](docs/Model/LighthouseFieldData.md)
- [LighthouseMetrics](docs/Model/LighthouseMetrics.md)
- [LighthousePageMeasurement](docs/Model/LighthousePageMeasurement.md)
- [LighthousePageReport](docs/Model/LighthousePageReport.md)
- [LighthouseReportHistoryResponse](docs/Model/LighthouseReportHistoryResponse.md)
- [LighthouseReportRequest](docs/Model/LighthouseReportRequest.md)
- [LighthouseReportResponse](docs/Model/LighthouseReportResponse.md)
- [LighthouseReportSummaryResponse](docs/Model/LighthouseReportSummaryResponse.md)
- [LighthouseResourceType](docs/Model/LighthouseResourceType.md)
- [LighthouseResources](docs/Model/LighthouseResources.md)
- [Limit](docs/Model/Limit.md)
- [LinkAiCitationsSchema](docs/Model/LinkAiCitationsSchema.md)
- [LinkBuildingSettingsResponse](docs/Model/LinkBuildingSettingsResponse.md)
- [LinkBuildingSettingsUpdateRequest](docs/Model/LinkBuildingSettingsUpdateRequest.md)
- [LinkClusterSchema](docs/Model/LinkClusterSchema.md)
- [LinkContentMatchSchema](docs/Model/LinkContentMatchSchema.md)
- [LinkDemandEvidence](docs/Model/LinkDemandEvidence.md)
- [LinkDemandPlannerProvenance](docs/Model/LinkDemandPlannerProvenance.md)
- [LinkDomainPriceInput](docs/Model/LinkDomainPriceInput.md)
- [LinkImpactLinkSchema](docs/Model/LinkImpactLinkSchema.md)
- [LinkImpactPointSchema](docs/Model/LinkImpactPointSchema.md)
- [LinkKeywordMatch](docs/Model/LinkKeywordMatch.md)
- [LinkLocalesResponse](docs/Model/LinkLocalesResponse.md)
- [LinkOfferAnalysisResponse](docs/Model/LinkOfferAnalysisResponse.md)
- [LinkOfferEvaluationResponse](docs/Model/LinkOfferEvaluationResponse.md)
- [LinkOfferRequest](docs/Model/LinkOfferRequest.md)
- [LinkPageLabelsSchema](docs/Model/LinkPageLabelsSchema.md)
- [LinkPageRefreshRequest](docs/Model/LinkPageRefreshRequest.md)
- [LinkPageRefreshResponse](docs/Model/LinkPageRefreshResponse.md)
- [LinkPartnerCreateRequest](docs/Model/LinkPartnerCreateRequest.md)
- [LinkPartnerCurrenciesResponse](docs/Model/LinkPartnerCurrenciesResponse.md)
- [LinkPartnerDomainsAppendRequest](docs/Model/LinkPartnerDomainsAppendRequest.md)
- [LinkPartnerEconomicsSchema](docs/Model/LinkPartnerEconomicsSchema.md)
- [LinkPartnerListResponse](docs/Model/LinkPartnerListResponse.md)
- [LinkPartnerOfferedDomainSchema](docs/Model/LinkPartnerOfferedDomainSchema.md)
- [LinkPartnerSchema](docs/Model/LinkPartnerSchema.md)
- [LinkPartnerSpendSchema](docs/Model/LinkPartnerSpendSchema.md)
- [LinkPartnerStage](docs/Model/LinkPartnerStage.md)
- [LinkPartnerUpdateRequest](docs/Model/LinkPartnerUpdateRequest.md)
- [LinkPartnerUpdateRequestDomainPricesValue](docs/Model/LinkPartnerUpdateRequestDomainPricesValue.md)
- [LinkPlacementListResponse](docs/Model/LinkPlacementListResponse.md)
- [LinkPlacementSchema](docs/Model/LinkPlacementSchema.md)
- [LinkPlacementSort](docs/Model/LinkPlacementSort.md)
- [LinkPolicySchema](docs/Model/LinkPolicySchema.md)
- [LinkPreviewMatchSchema](docs/Model/LinkPreviewMatchSchema.md)
- [LinkPreviewResponse](docs/Model/LinkPreviewResponse.md)
- [LinkProspectAddRequest](docs/Model/LinkProspectAddRequest.md)
- [LinkProspectAddResponse](docs/Model/LinkProspectAddResponse.md)
- [LinkPublicProfileCreateRequest](docs/Model/LinkPublicProfileCreateRequest.md)
- [LinkPublicProfileResponse](docs/Model/LinkPublicProfileResponse.md)
- [LinkRelevance](docs/Model/LinkRelevance.md)
- [LinkResourceType](docs/Model/LinkResourceType.md)
- [LinkRiskReasonSchema](docs/Model/LinkRiskReasonSchema.md)
- [LinkRiskSchema](docs/Model/LinkRiskSchema.md)
- [LinkRuleBulkFilter](docs/Model/LinkRuleBulkFilter.md)
- [LinkRuleBulkIdsRequest](docs/Model/LinkRuleBulkIdsRequest.md)
- [LinkRuleBulkLocaleRequest](docs/Model/LinkRuleBulkLocaleRequest.md)
- [LinkRuleBulkPriorityRequest](docs/Model/LinkRuleBulkPriorityRequest.md)
- [LinkRuleBulkResultResponse](docs/Model/LinkRuleBulkResultResponse.md)
- [LinkRuleBulkStatusRequest](docs/Model/LinkRuleBulkStatusRequest.md)
- [LinkRuleCapacityResponse](docs/Model/LinkRuleCapacityResponse.md)
- [LinkRuleCreateRequest](docs/Model/LinkRuleCreateRequest.md)
- [LinkRuleImportStartResponse](docs/Model/LinkRuleImportStartResponse.md)
- [LinkRuleListResponse](docs/Model/LinkRuleListResponse.md)
- [LinkRuleSchema](docs/Model/LinkRuleSchema.md)
- [LinkRuleSort](docs/Model/LinkRuleSort.md)
- [LinkRuleSortOrder](docs/Model/LinkRuleSortOrder.md)
- [LinkRuleStatus](docs/Model/LinkRuleStatus.md)
- [LinkRuleUpdateRequest](docs/Model/LinkRuleUpdateRequest.md)
- [LinkRunListResponse](docs/Model/LinkRunListResponse.md)
- [LinkRunSchema](docs/Model/LinkRunSchema.md)
- [LinkRunSort](docs/Model/LinkRunSort.md)
- [LinkSiteSummarySchema](docs/Model/LinkSiteSummarySchema.md)
- [LinkSuggestionBulkEnabledRequest](docs/Model/LinkSuggestionBulkEnabledRequest.md)
- [LinkSuggestionBulkFilter](docs/Model/LinkSuggestionBulkFilter.md)
- [LinkSuggestionBulkResultResponse](docs/Model/LinkSuggestionBulkResultResponse.md)
- [LinkSuggestionListResponse](docs/Model/LinkSuggestionListResponse.md)
- [LinkSuggestionSort](docs/Model/LinkSuggestionSort.md)
- [LinkTargetAnchorMixResponse](docs/Model/LinkTargetAnchorMixResponse.md)
- [LinkTargetCandidateSchema](docs/Model/LinkTargetCandidateSchema.md)
- [LinkTargetCandidatesResponse](docs/Model/LinkTargetCandidatesResponse.md)
- [LinkTargetCreateRequest](docs/Model/LinkTargetCreateRequest.md)
- [LinkTargetImpactResponse](docs/Model/LinkTargetImpactResponse.md)
- [LinkTargetListResponse](docs/Model/LinkTargetListResponse.md)
- [LinkTargetPriority](docs/Model/LinkTargetPriority.md)
- [LinkTargetSchema](docs/Model/LinkTargetSchema.md)
- [LinkTargetUpdateRequest](docs/Model/LinkTargetUpdateRequest.md)
- [LinkedInAudienceResponse](docs/Model/LinkedInAudienceResponse.md)
- [LinkedInAudienceRowResponse](docs/Model/LinkedInAudienceRowResponse.md)
- [LinkedInAudienceTotalsResponse](docs/Model/LinkedInAudienceTotalsResponse.md)
- [LinkedInBudgetCampaignResponse](docs/Model/LinkedInBudgetCampaignResponse.md)
- [LinkedInBudgetGroupResponse](docs/Model/LinkedInBudgetGroupResponse.md)
- [LinkedInBudgetsResponse](docs/Model/LinkedInBudgetsResponse.md)
- [LinkedInCampaignGroupRowResponse](docs/Model/LinkedInCampaignGroupRowResponse.md)
- [LinkedInCampaignGroupsResponse](docs/Model/LinkedInCampaignGroupsResponse.md)
- [LinkedInCampaignRowResponse](docs/Model/LinkedInCampaignRowResponse.md)
- [LinkedInCampaignsResponse](docs/Model/LinkedInCampaignsResponse.md)
- [LinkedInCompaniesResponse](docs/Model/LinkedInCompaniesResponse.md)
- [LinkedInCompanyRowResponse](docs/Model/LinkedInCompanyRowResponse.md)
- [LinkedInCompanyTotalsResponse](docs/Model/LinkedInCompanyTotalsResponse.md)
- [LinkedInConversionsDayResponse](docs/Model/LinkedInConversionsDayResponse.md)
- [LinkedInConversionsGroupResponse](docs/Model/LinkedInConversionsGroupResponse.md)
- [LinkedInConversionsMetricsResponse](docs/Model/LinkedInConversionsMetricsResponse.md)
- [LinkedInConversionsResponse](docs/Model/LinkedInConversionsResponse.md)
- [LinkedInCostTrendMonthResponse](docs/Model/LinkedInCostTrendMonthResponse.md)
- [LinkedInCostTrendsResponse](docs/Model/LinkedInCostTrendsResponse.md)
- [LinkedInCreativeRowResponse](docs/Model/LinkedInCreativeRowResponse.md)
- [LinkedInCreativesResponse](docs/Model/LinkedInCreativesResponse.md)
- [LinkedInFilterOptionResponse](docs/Model/LinkedInFilterOptionResponse.md)
- [LinkedInFilterOptionsResponse](docs/Model/LinkedInFilterOptionsResponse.md)
- [LinkedInFrequencyAccountResponse](docs/Model/LinkedInFrequencyAccountResponse.md)
- [LinkedInFrequencyGroupResponse](docs/Model/LinkedInFrequencyGroupResponse.md)
- [LinkedInFrequencyPointResponse](docs/Model/LinkedInFrequencyPointResponse.md)
- [LinkedInFrequencyResponse](docs/Model/LinkedInFrequencyResponse.md)
- [LinkedInFrequencyThresholdsResponse](docs/Model/LinkedInFrequencyThresholdsResponse.md)
- [LinkedInMetricChangeResponse](docs/Model/LinkedInMetricChangeResponse.md)
- [LinkedInMoversMetricsResponse](docs/Model/LinkedInMoversMetricsResponse.md)
- [LinkedInMoversResponse](docs/Model/LinkedInMoversResponse.md)
- [LinkedInMoversRowResponse](docs/Model/LinkedInMoversRowResponse.md)
- [LinkedInPacingMonthResponse](docs/Model/LinkedInPacingMonthResponse.md)
- [LinkedInPacingResponse](docs/Model/LinkedInPacingResponse.md)
- [LinkedInPerformanceDayResponse](docs/Model/LinkedInPerformanceDayResponse.md)
- [LinkedInPerformanceResponse](docs/Model/LinkedInPerformanceResponse.md)
- [LinkedInReportWindowResponse](docs/Model/LinkedInReportWindowResponse.md)
- [LinkedInRestatementDayResponse](docs/Model/LinkedInRestatementDayResponse.md)
- [LinkedInRestatementMaturityResponse](docs/Model/LinkedInRestatementMaturityResponse.md)
- [LinkedInRestatementResponse](docs/Model/LinkedInRestatementResponse.md)
- [LinkedInWeekdayResponse](docs/Model/LinkedInWeekdayResponse.md)
- [LinkedInWeekdayRowResponse](docs/Model/LinkedInWeekdayRowResponse.md)
- [LinkedInWeekdayTotalsResponse](docs/Model/LinkedInWeekdayTotalsResponse.md)
- [LlmsCheckResultSchema](docs/Model/LlmsCheckResultSchema.md)
- [LlmsReviewComparisonResponse](docs/Model/LlmsReviewComparisonResponse.md)
- [LlmsReviewComparisonRow](docs/Model/LlmsReviewComparisonRow.md)
- [LlmsReviewReportResponse](docs/Model/LlmsReviewReportResponse.md)
- [LlmsReviewReprocessResponse](docs/Model/LlmsReviewReprocessResponse.md)
- [LlmsTxtActivitySchema](docs/Model/LlmsTxtActivitySchema.md)
- [LocalResultBrandMention](docs/Model/LocalResultBrandMention.md)
- [LocalResultCollector](docs/Model/LocalResultCollector.md)
- [LocalResultCompetitorMention](docs/Model/LocalResultCompetitorMention.md)
- [LocalResultDomainMention](docs/Model/LocalResultDomainMention.md)
- [LocalResultEngine](docs/Model/LocalResultEngine.md)
- [LocalResultItem](docs/Model/LocalResultItem.md)
- [LocalResultSource](docs/Model/LocalResultSource.md)
- [LocalResultStatus](docs/Model/LocalResultStatus.md)
- [LogEntryLevel](docs/Model/LogEntryLevel.md)
- [LogEntryType](docs/Model/LogEntryType.md)
- [LogResponse](docs/Model/LogResponse.md)
- [LogsSearchRequest](docs/Model/LogsSearchRequest.md)
- [LosingPageOverviewResponse](docs/Model/LosingPageOverviewResponse.md)
- [LosingPagesOverviewResponse](docs/Model/LosingPagesOverviewResponse.md)
- [LostLinkSchema](docs/Model/LostLinkSchema.md)
- [LostLinksResponse](docs/Model/LostLinksResponse.md)
- [MCPCapabilityBinding](docs/Model/MCPCapabilityBinding.md)
- [MCPConnectorAuthPayload](docs/Model/MCPConnectorAuthPayload.md)
- [MCPConnectorCreateRequest](docs/Model/MCPConnectorCreateRequest.md)
- [MCPConnectorOAuthAuthorizationUrlResponse](docs/Model/MCPConnectorOAuthAuthorizationUrlResponse.md)
- [MCPConnectorOAuthStartResponse](docs/Model/MCPConnectorOAuthStartResponse.md)
- [MCPConnectorResponse](docs/Model/MCPConnectorResponse.md)
- [MCPConnectorSearchRequest](docs/Model/MCPConnectorSearchRequest.md)
- [MCPConnectorTestResponse](docs/Model/MCPConnectorTestResponse.md)
- [MCPConnectorTestTool](docs/Model/MCPConnectorTestTool.md)
- [MCPConnectorUpdateRequest](docs/Model/MCPConnectorUpdateRequest.md)
- [MCPServerBulkDeleteRequest](docs/Model/MCPServerBulkDeleteRequest.md)
- [MCPServerCreateRequest](docs/Model/MCPServerCreateRequest.md)
- [MCPServerResponse](docs/Model/MCPServerResponse.md)
- [MCPServerSearchRequest](docs/Model/MCPServerSearchRequest.md)
- [MCPSubServerBinding](docs/Model/MCPSubServerBinding.md)
- [ManualSessionClosedResponse](docs/Model/ManualSessionClosedResponse.md)
- [MarketGrain](docs/Model/MarketGrain.md)
- [MarketRollupResponse](docs/Model/MarketRollupResponse.md)
- [MarketRollupRowSchema](docs/Model/MarketRollupRowSchema.md)
- [MarketingAccessResponse](docs/Model/MarketingAccessResponse.md)
- [MarketingAudienceRequest](docs/Model/MarketingAudienceRequest.md)
- [MarketingChannelKind](docs/Model/MarketingChannelKind.md)
- [MarketingConsentRequest](docs/Model/MarketingConsentRequest.md)
- [MarketingConsentResponse](docs/Model/MarketingConsentResponse.md)
- [MarketingTestSendRequest](docs/Model/MarketingTestSendRequest.md)
- [MarketingVariableResponse](docs/Model/MarketingVariableResponse.md)
- [MartTable](docs/Model/MartTable.md)
- [MatchFilter](docs/Model/MatchFilter.md)
- [MemoryDocumentProcessRequest](docs/Model/MemoryDocumentProcessRequest.md)
- [MemoryDocumentUploadResponse](docs/Model/MemoryDocumentUploadResponse.md)
- [MemoryMessageResponse](docs/Model/MemoryMessageResponse.md)
- [MemoryNodeDetailResponse](docs/Model/MemoryNodeDetailResponse.md)
- [MemoryNodeNameSearchRequest](docs/Model/MemoryNodeNameSearchRequest.md)
- [MemoryNodePathSearchRequest](docs/Model/MemoryNodePathSearchRequest.md)
- [MemoryNodeResponse](docs/Model/MemoryNodeResponse.md)
- [MemorySearchRequest](docs/Model/MemorySearchRequest.md)
- [MemorySearchResponse](docs/Model/MemorySearchResponse.md)
- [MerchantMetadata](docs/Model/MerchantMetadata.md)
- [MessageFeedback](docs/Model/MessageFeedback.md)
- [MessageType](docs/Model/MessageType.md)
- [MetaCampaignRowResponse](docs/Model/MetaCampaignRowResponse.md)
- [MetaCampaignsResponse](docs/Model/MetaCampaignsResponse.md)
- [MetaFilterOptionResponse](docs/Model/MetaFilterOptionResponse.md)
- [MetaFilterOptionsResponse](docs/Model/MetaFilterOptionsResponse.md)
- [MetaPerformanceDayResponse](docs/Model/MetaPerformanceDayResponse.md)
- [MetaPerformanceResponse](docs/Model/MetaPerformanceResponse.md)
- [MetaScalingAccountActionResponse](docs/Model/MetaScalingAccountActionResponse.md)
- [MetaScalingCacCeilingsResponse](docs/Model/MetaScalingCacCeilingsResponse.md)
- [MetaScalingCurrentSpendResponse](docs/Model/MetaScalingCurrentSpendResponse.md)
- [MetaScalingCustomerValueResponse](docs/Model/MetaScalingCustomerValueResponse.md)
- [MetaScalingLtvPointResponse](docs/Model/MetaScalingLtvPointResponse.md)
- [MetaScalingMarginalCacResponse](docs/Model/MetaScalingMarginalCacResponse.md)
- [MetaScalingPayloadResponse](docs/Model/MetaScalingPayloadResponse.md)
- [MetaScalingProfitDeltaResponse](docs/Model/MetaScalingProfitDeltaResponse.md)
- [MetaScalingSpendCorridorResponse](docs/Model/MetaScalingSpendCorridorResponse.md)
- [MetaScalingSpendTierResponse](docs/Model/MetaScalingSpendTierResponse.md)
- [MetaScalingStepResponse](docs/Model/MetaScalingStepResponse.md)
- [MetaScalingSummaryResponse](docs/Model/MetaScalingSummaryResponse.md)
- [Metadata](docs/Model/Metadata.md)
- [MetricAvailability](docs/Model/MetricAvailability.md)
- [MetricChannelInput](docs/Model/MetricChannelInput.md)
- [MetricImpactSchema](docs/Model/MetricImpactSchema.md)
- [MissingAngleSchema](docs/Model/MissingAngleSchema.md)
- [MissingCostMarginPct](docs/Model/MissingCostMarginPct.md)
- [MissingSelfReferenceSchema](docs/Model/MissingSelfReferenceSchema.md)
- [MmmCampaignGroupSuggestionRequest](docs/Model/MmmCampaignGroupSuggestionRequest.md)
- [MmmCampaignGroupSuggestionResponse](docs/Model/MmmCampaignGroupSuggestionResponse.md)
- [MmmCampaignListResponse](docs/Model/MmmCampaignListResponse.md)
- [MmmCampaignNameRule](docs/Model/MmmCampaignNameRule.md)
- [MmmCampaignResponse](docs/Model/MmmCampaignResponse.md)
- [MmmChannelMapping](docs/Model/MmmChannelMapping.md)
- [MmmChannelSource](docs/Model/MmmChannelSource.md)
- [MmmConversionGoal](docs/Model/MmmConversionGoal.md)
- [MmmConversionSourceResponse](docs/Model/MmmConversionSourceResponse.md)
- [MmmCustomCostSourceResponse](docs/Model/MmmCustomCostSourceResponse.md)
- [MmmDiagnostics](docs/Model/MmmDiagnostics.md)
- [MmmGa4EventListResponse](docs/Model/MmmGa4EventListResponse.md)
- [MmmGa4EventResponse](docs/Model/MmmGa4EventResponse.md)
- [MmmJobListResponse](docs/Model/MmmJobListResponse.md)
- [MmmJobProgress](docs/Model/MmmJobProgress.md)
- [MmmJobResponse](docs/Model/MmmJobResponse.md)
- [MmmJobStartRequest](docs/Model/MmmJobStartRequest.md)
- [MmmMarketingChannelSourceResponse](docs/Model/MmmMarketingChannelSourceResponse.md)
- [MmmModelCreateRequest](docs/Model/MmmModelCreateRequest.md)
- [MmmModelListResponse](docs/Model/MmmModelListResponse.md)
- [MmmModelResponse](docs/Model/MmmModelResponse.md)
- [MmmModelResult](docs/Model/MmmModelResult.md)
- [MmmModelSummaryResponse](docs/Model/MmmModelSummaryResponse.md)
- [MmmModelUpdateRequest](docs/Model/MmmModelUpdateRequest.md)
- [MmmModelVersionListResponse](docs/Model/MmmModelVersionListResponse.md)
- [MmmModelVersionResponse](docs/Model/MmmModelVersionResponse.md)
- [MmmOrganicChannelKeyResponse](docs/Model/MmmOrganicChannelKeyResponse.md)
- [MmmOutcome](docs/Model/MmmOutcome.md)
- [MmmPriorMetadata](docs/Model/MmmPriorMetadata.md)
- [MmmPriorSensitivity](docs/Model/MmmPriorSensitivity.md)
- [MmmPriorSensitivityRun](docs/Model/MmmPriorSensitivityRun.md)
- [MmmPurpose](docs/Model/MmmPurpose.md)
- [MmmReadinessIssueResponse](docs/Model/MmmReadinessIssueResponse.md)
- [MmmReadinessResponse](docs/Model/MmmReadinessResponse.md)
- [MmmScenarioListResponse](docs/Model/MmmScenarioListResponse.md)
- [MmmScenarioResponse](docs/Model/MmmScenarioResponse.md)
- [MmmScenarioResult](docs/Model/MmmScenarioResult.md)
- [MmmScenarioStartRequest](docs/Model/MmmScenarioStartRequest.md)
- [MmmSourceChannelResponse](docs/Model/MmmSourceChannelResponse.md)
- [MmmSourceConnectionResponse](docs/Model/MmmSourceConnectionResponse.md)
- [MmmSourceMetadataResponse](docs/Model/MmmSourceMetadataResponse.md)
- [MmmSourceOutcomeResponse](docs/Model/MmmSourceOutcomeResponse.md)
- [MmmSuggestedCampaignGroupResponse](docs/Model/MmmSuggestedCampaignGroupResponse.md)
- [MmmTimePoint](docs/Model/MmmTimePoint.md)
- [MmmTrainingPhase](docs/Model/MmmTrainingPhase.md)
- [MmmWorkspaceStatusResponse](docs/Model/MmmWorkspaceStatusResponse.md)
- [ModelCapabilitiesResponse](docs/Model/ModelCapabilitiesResponse.md)
- [ModelCategoryResponse](docs/Model/ModelCategoryResponse.md)
- [ModelLimitsResponse](docs/Model/ModelLimitsResponse.md)
- [ModelResponse](docs/Model/ModelResponse.md)
- [MoveReason](docs/Model/MoveReason.md)
- [MoverCauseKind](docs/Model/MoverCauseKind.md)
- [MoverCauseWarning](docs/Model/MoverCauseWarning.md)
- [MoverContextKind](docs/Model/MoverContextKind.md)
- [MsgCountFilter](docs/Model/MsgCountFilter.md)
- [NGramChannel](docs/Model/NGramChannel.md)
- [NearestRivalSchema](docs/Model/NearestRivalSchema.md)
- [NegativeFeedback](docs/Model/NegativeFeedback.md)
- [NetDeltaPercent](docs/Model/NetDeltaPercent.md)
- [NetworkDomainSchema](docs/Model/NetworkDomainSchema.md)
- [NetworkLinkSchema](docs/Model/NetworkLinkSchema.md)
- [NewCustomerAcquisitionResponse](docs/Model/NewCustomerAcquisitionResponse.md)
- [NewCustomerCacDayResponse](docs/Model/NewCustomerCacDayResponse.md)
- [NewCustomerCacResponse](docs/Model/NewCustomerCacResponse.md)
- [NewPageCandidateResponse](docs/Model/NewPageCandidateResponse.md)
- [NewPageItem](docs/Model/NewPageItem.md)
- [NewPagesInsight](docs/Model/NewPagesInsight.md)
- [NodeDetailRequest](docs/Model/NodeDetailRequest.md)
- [NodeUpdateRequest](docs/Model/NodeUpdateRequest.md)
- [NonCanonicalWithImpressionsSchema](docs/Model/NonCanonicalWithImpressionsSchema.md)
- [NonReciprocalAlternateSchema](docs/Model/NonReciprocalAlternateSchema.md)
- [NotificationDeliveriesResponse](docs/Model/NotificationDeliveriesResponse.md)
- [NotificationDeliveryHtmlResponse](docs/Model/NotificationDeliveryHtmlResponse.md)
- [NotificationDeliveryItemSchema](docs/Model/NotificationDeliveryItemSchema.md)
- [NotificationDeliveryStatus](docs/Model/NotificationDeliveryStatus.md)
- [NotificationSettingsManager](docs/Model/NotificationSettingsManager.md)
- [NotificationSettingsResponse](docs/Model/NotificationSettingsResponse.md)
- [NotificationSettingsUpdateRequest](docs/Model/NotificationSettingsUpdateRequest.md)
- [ObservabilityDriverResponse](docs/Model/ObservabilityDriverResponse.md)
- [ObservedValue](docs/Model/ObservedValue.md)
- [OllamaListModelsRequest](docs/Model/OllamaListModelsRequest.md)
- [OllamaListModelsResponse](docs/Model/OllamaListModelsResponse.md)
- [OnboardingPrimaryGoal](docs/Model/OnboardingPrimaryGoal.md)
- [OnboardingProfileRequest](docs/Model/OnboardingProfileRequest.md)
- [OnboardingStateResponse](docs/Model/OnboardingStateResponse.md)
- [OpportunityDateRange](docs/Model/OpportunityDateRange.md)
- [OpportunityTypeSummary](docs/Model/OpportunityTypeSummary.md)
- [OptOutImportResponse](docs/Model/OptOutImportResponse.md)
- [OptimizedPromptResponse](docs/Model/OptimizedPromptResponse.md)
- [OrderState](docs/Model/OrderState.md)
- [OrganicOverviewResponse](docs/Model/OrganicOverviewResponse.md)
- [OrganicReportFreshnessResponse](docs/Model/OrganicReportFreshnessResponse.md)
- [OrganicSearchGroup](docs/Model/OrganicSearchGroup.md)
- [OrganicSearchSort](docs/Model/OrganicSearchSort.md)
- [OverviewDestinationResponse](docs/Model/OverviewDestinationResponse.md)
- [OverviewFlagResponse](docs/Model/OverviewFlagResponse.md)
- [PageFamilyDateRangeSchema](docs/Model/PageFamilyDateRangeSchema.md)
- [PageFamilyHealthResponse](docs/Model/PageFamilyHealthResponse.md)
- [PageFamilyLanguageTotalSchema](docs/Model/PageFamilyLanguageTotalSchema.md)
- [PageFamilyTrafficMemberSchema](docs/Model/PageFamilyTrafficMemberSchema.md)
- [PageFamilyTrafficResponse](docs/Model/PageFamilyTrafficResponse.md)
- [PageFamilyTrafficSchema](docs/Model/PageFamilyTrafficSchema.md)
- [PageFitSchema](docs/Model/PageFitSchema.md)
- [PageQueryMode](docs/Model/PageQueryMode.md)
- [PageTrafficTotalsSchema](docs/Model/PageTrafficTotalsSchema.md)
- [Pagination](docs/Model/Pagination.md)
- [PaidBreakdownSort](docs/Model/PaidBreakdownSort.md)
- [PaidGapsSort](docs/Model/PaidGapsSort.md)
- [PaidHourItem](docs/Model/PaidHourItem.md)
- [PaidInsight](docs/Model/PaidInsight.md)
- [PaidKeywordPagePairSort](docs/Model/PaidKeywordPagePairSort.md)
- [PaidKeywordSort](docs/Model/PaidKeywordSort.md)
- [PaidPoint](docs/Model/PaidPoint.md)
- [PaidSearchTermSort](docs/Model/PaidSearchTermSort.md)
- [ParetoBasis](docs/Model/ParetoBasis.md)
- [PartnerNetworkLinkSchema](docs/Model/PartnerNetworkLinkSchema.md)
- [PartnerNetworkResponse](docs/Model/PartnerNetworkResponse.md)
- [PartnerRefSchema](docs/Model/PartnerRefSchema.md)
- [PausedReason](docs/Model/PausedReason.md)
- [PaymentFeePct](docs/Model/PaymentFeePct.md)
- [PaymentMethodKind](docs/Model/PaymentMethodKind.md)
- [PerDayFeedback](docs/Model/PerDayFeedback.md)
- [PerDaySessionDurationResponse](docs/Model/PerDaySessionDurationResponse.md)
- [PhotoAIEffectResponse](docs/Model/PhotoAIEffectResponse.md)
- [PhotoAIStyleResponse](docs/Model/PhotoAIStyleResponse.md)
- [PhotoAITemplateResponse](docs/Model/PhotoAITemplateResponse.md)
- [PlannerConnectionState](docs/Model/PlannerConnectionState.md)
- [PlannerKeywordMetrics](docs/Model/PlannerKeywordMetrics.md)
- [PlannerMonth](docs/Model/PlannerMonth.md)
- [PlannerNetwork](docs/Model/PlannerNetwork.md)
- [PlannerProvenance](docs/Model/PlannerProvenance.md)
- [PlannerStatus](docs/Model/PlannerStatus.md)
- [PlannerTargetingEcho](docs/Model/PlannerTargetingEcho.md)
- [PlannerUsage](docs/Model/PlannerUsage.md)
- [PointerType](docs/Model/PointerType.md)
- [PollImprovedPromptRequest](docs/Model/PollImprovedPromptRequest.md)
- [PositionMoverCauseResponse](docs/Model/PositionMoverCauseResponse.md)
- [PositionMoverCausesResponse](docs/Model/PositionMoverCausesResponse.md)
- [PositionMoverCausesRowResponse](docs/Model/PositionMoverCausesRowResponse.md)
- [PositionMoverContextEventResponse](docs/Model/PositionMoverContextEventResponse.md)
- [PositionMoverCrossingCellResponse](docs/Model/PositionMoverCrossingCellResponse.md)
- [PositionMoverCrossingResponse](docs/Model/PositionMoverCrossingResponse.md)
- [PositionMoverDailyCountsResponse](docs/Model/PositionMoverDailyCountsResponse.md)
- [PositionMoverDailyMovementResponse](docs/Model/PositionMoverDailyMovementResponse.md)
- [PositionMoverGrain](docs/Model/PositionMoverGrain.md)
- [PositionMoverGroup](docs/Model/PositionMoverGroup.md)
- [PositionMoverPointResponse](docs/Model/PositionMoverPointResponse.md)
- [PositionMoverSegmentAxis](docs/Model/PositionMoverSegmentAxis.md)
- [PositionMoverSegmentMetricsResponse](docs/Model/PositionMoverSegmentMetricsResponse.md)
- [PositionMoverSegmentsResponse](docs/Model/PositionMoverSegmentsResponse.md)
- [PositionMoversCountsResponse](docs/Model/PositionMoversCountsResponse.md)
- [PositionMoversDateRangeResponse](docs/Model/PositionMoversDateRangeResponse.md)
- [PositionMoversResponse](docs/Model/PositionMoversResponse.md)
- [PositiveFeedback](docs/Model/PositiveFeedback.md)
- [PostValue](docs/Model/PostValue.md)
- [PowerBIWorkspaceResponse](docs/Model/PowerBIWorkspaceResponse.md)
- [PowerBIWorkspacesResponse](docs/Model/PowerBIWorkspacesResponse.md)
- [PreviousValue](docs/Model/PreviousValue.md)
- [ProductBrandingResponse](docs/Model/ProductBrandingResponse.md)
- [ProductFruitsKBCategoryResponse](docs/Model/ProductFruitsKBCategoryResponse.md)
- [ProductFruitsKBLanguagesResponse](docs/Model/ProductFruitsKBLanguagesResponse.md)
- [ProfitTrueDayResponse](docs/Model/ProfitTrueDayResponse.md)
- [ProfitTrueRoasResponse](docs/Model/ProfitTrueRoasResponse.md)
- [ProjectInboxEntryResponse](docs/Model/ProjectInboxEntryResponse.md)
- [ProjectInboxSearchRequest](docs/Model/ProjectInboxSearchRequest.md)
- [ProjectInboxSearchResponse](docs/Model/ProjectInboxSearchResponse.md)
- [ProjectInboxUnreadCountResponse](docs/Model/ProjectInboxUnreadCountResponse.md)
- [ProjectIssueBulkDeleteResponse](docs/Model/ProjectIssueBulkDeleteResponse.md)
- [ProjectIssueBulkReopenResponse](docs/Model/ProjectIssueBulkReopenResponse.md)
- [ProjectIssueCommentArtefactResponse](docs/Model/ProjectIssueCommentArtefactResponse.md)
- [ProjectIssueCommentCreate](docs/Model/ProjectIssueCommentCreate.md)
- [ProjectIssueCommentResponse](docs/Model/ProjectIssueCommentResponse.md)
- [ProjectIssueCreate](docs/Model/ProjectIssueCreate.md)
- [ProjectIssueResponse](docs/Model/ProjectIssueResponse.md)
- [ProjectIssueSearchRequest](docs/Model/ProjectIssueSearchRequest.md)
- [ProjectIssueSearchResponse](docs/Model/ProjectIssueSearchResponse.md)
- [ProjectIssueTagCreate](docs/Model/ProjectIssueTagCreate.md)
- [ProjectIssueTagResponse](docs/Model/ProjectIssueTagResponse.md)
- [ProjectIssueTagSearchRequest](docs/Model/ProjectIssueTagSearchRequest.md)
- [ProjectIssueTagUpdate](docs/Model/ProjectIssueTagUpdate.md)
- [ProjectIssueUpdate](docs/Model/ProjectIssueUpdate.md)
- [PromptCategoryCreateRequest](docs/Model/PromptCategoryCreateRequest.md)
- [PromptCategoryResponse](docs/Model/PromptCategoryResponse.md)
- [PromptCategorySearchRequest](docs/Model/PromptCategorySearchRequest.md)
- [PromptCategoryUpdateRequest](docs/Model/PromptCategoryUpdateRequest.md)
- [PromptCoverageAnalyzeOwnerResponse](docs/Model/PromptCoverageAnalyzeOwnerResponse.md)
- [PromptCoverageEntryResponse](docs/Model/PromptCoverageEntryResponse.md)
- [PromptCoverageOwnerRequest](docs/Model/PromptCoverageOwnerRequest.md)
- [PromptCoverageRecomputeResponse](docs/Model/PromptCoverageRecomputeResponse.md)
- [PromptCoverageResponse](docs/Model/PromptCoverageResponse.md)
- [PromptCreateRequest](docs/Model/PromptCreateRequest.md)
- [PromptKeywordResearch](docs/Model/PromptKeywordResearch.md)
- [PromptKeywordResearchQuery](docs/Model/PromptKeywordResearchQuery.md)
- [PromptKeywordResearchView](docs/Model/PromptKeywordResearchView.md)
- [PromptOptimizerRequest](docs/Model/PromptOptimizerRequest.md)
- [PromptOwnerCandidateComparisonPageResponse](docs/Model/PromptOwnerCandidateComparisonPageResponse.md)
- [PromptOwnerCandidateComparisonResponse](docs/Model/PromptOwnerCandidateComparisonResponse.md)
- [PromptOwnerCandidateContextResponse](docs/Model/PromptOwnerCandidateContextResponse.md)
- [PromptOwnerCandidateDateRangeResponse](docs/Model/PromptOwnerCandidateDateRangeResponse.md)
- [PromptOwnerCandidateResponse](docs/Model/PromptOwnerCandidateResponse.md)
- [PromptOwnerKeywordEvidenceResponse](docs/Model/PromptOwnerKeywordEvidenceResponse.md)
- [PromptOwnerResponse](docs/Model/PromptOwnerResponse.md)
- [PromptRefSchema](docs/Model/PromptRefSchema.md)
- [PromptResearchStatus](docs/Model/PromptResearchStatus.md)
- [PromptResponse](docs/Model/PromptResponse.md)
- [PromptSearchRequest](docs/Model/PromptSearchRequest.md)
- [PromptUpdateRequest](docs/Model/PromptUpdateRequest.md)
- [ProviderVisibilitySchema](docs/Model/ProviderVisibilitySchema.md)
- [PublicBrandingResponse](docs/Model/PublicBrandingResponse.md)
- [PublicStatusIncidentSchema](docs/Model/PublicStatusIncidentSchema.md)
- [PublicStatusMonitorSchema](docs/Model/PublicStatusMonitorSchema.md)
- [PublicStatusPageResponse](docs/Model/PublicStatusPageResponse.md)
- [PublicStatusSubscribeRequest](docs/Model/PublicStatusSubscribeRequest.md)
- [PublicStatusSubscribeResponse](docs/Model/PublicStatusSubscribeResponse.md)
- [QuadrantScope](docs/Model/QuadrantScope.md)
- [QuadrantVisibilityAxis](docs/Model/QuadrantVisibilityAxis.md)
- [QueryCoverageSort](docs/Model/QueryCoverageSort.md)
- [QueryDemandRequest](docs/Model/QueryDemandRequest.md)
- [QueryDemandResult](docs/Model/QueryDemandResult.md)
- [QueryDemandRow](docs/Model/QueryDemandRow.md)
- [QuerySimilarityRequest](docs/Model/QuerySimilarityRequest.md)
- [QuerySimilarityTaskRequest](docs/Model/QuerySimilarityTaskRequest.md)
- [QueueCancelledResponse](docs/Model/QueueCancelledResponse.md)
- [QueueRecipientResponse](docs/Model/QueueRecipientResponse.md)
- [QueuedItemResponse](docs/Model/QueuedItemResponse.md)
- [RangeFilter](docs/Model/RangeFilter.md)
- [RankedOpportunity](docs/Model/RankedOpportunity.md)
- [RankingSwingItem](docs/Model/RankingSwingItem.md)
- [RankingsEngineResponse](docs/Model/RankingsEngineResponse.md)
- [RankingsInsight](docs/Model/RankingsInsight.md)
- [RankingsLicenseResponse](docs/Model/RankingsLicenseResponse.md)
- [RankingsMetaResponse](docs/Model/RankingsMetaResponse.md)
- [RankingsReportInfoResponse](docs/Model/RankingsReportInfoResponse.md)
- [RankingsReportResponse](docs/Model/RankingsReportResponse.md)
- [RankingsWeekResponse](docs/Model/RankingsWeekResponse.md)
- [RecentCheckSchema](docs/Model/RecentCheckSchema.md)
- [RecentChecksResponse](docs/Model/RecentChecksResponse.md)
- [ReferenceDeltaPercent](docs/Model/ReferenceDeltaPercent.md)
- [ReferenceValue](docs/Model/ReferenceValue.md)
- [ReferringDomainsOverviewResponse](docs/Model/ReferringDomainsOverviewResponse.md)
- [RelationTimelineEntrySchema](docs/Model/RelationTimelineEntrySchema.md)
- [RelationTimelineResponse](docs/Model/RelationTimelineResponse.md)
- [ReportScheduleFrequency](docs/Model/ReportScheduleFrequency.md)
- [RequiredIntegration](docs/Model/RequiredIntegration.md)
- [ResponseCurvePoint](docs/Model/ResponseCurvePoint.md)
- [ResponseGetGscHourlyInsight](docs/Model/ResponseGetGscHourlyInsight.md)
- [RevenueShare](docs/Model/RevenueShare.md)
- [RobotsAnalysisSchema](docs/Model/RobotsAnalysisSchema.md)
- [RobotsBotConflictSchema](docs/Model/RobotsBotConflictSchema.md)
- [RobotsBotSchema](docs/Model/RobotsBotSchema.md)
- [Role](docs/Model/Role.md)
- [RunOutcome](docs/Model/RunOutcome.md)
- [RunStatus](docs/Model/RunStatus.md)
- [RunTrigger](docs/Model/RunTrigger.md)
- [RunnerActivityEventRequest](docs/Model/RunnerActivityEventRequest.md)
- [RunnerClaimResponse](docs/Model/RunnerClaimResponse.md)
- [RunnerHeartbeatRequest](docs/Model/RunnerHeartbeatRequest.md)
- [RunnerListResponse](docs/Model/RunnerListResponse.md)
- [RunnerLogRequest](docs/Model/RunnerLogRequest.md)
- [RunnerPriorityEntry](docs/Model/RunnerPriorityEntry.md)
- [RunnerPriorityEntryResponse](docs/Model/RunnerPriorityEntryResponse.md)
- [RunnerRegisterRequest](docs/Model/RunnerRegisterRequest.md)
- [RunnerRegisterResponse](docs/Model/RunnerRegisterResponse.md)
- [RunnerResponse](docs/Model/RunnerResponse.md)
- [RunnerResultRequest](docs/Model/RunnerResultRequest.md)
- [SanitizedFaqItem](docs/Model/SanitizedFaqItem.md)
- [SaturationDayResponse](docs/Model/SaturationDayResponse.md)
- [SaturationResponse](docs/Model/SaturationResponse.md)
- [ScheduleBulkDeleteRequest](docs/Model/ScheduleBulkDeleteRequest.md)
- [ScheduleBulkRunRequest](docs/Model/ScheduleBulkRunRequest.md)
- [ScheduleBulkUpdateItem](docs/Model/ScheduleBulkUpdateItem.md)
- [ScheduleBulkUpdateRequest](docs/Model/ScheduleBulkUpdateRequest.md)
- [ScheduleCreateRequest](docs/Model/ScheduleCreateRequest.md)
- [ScheduleFrequency](docs/Model/ScheduleFrequency.md)
- [ScheduleResponse](docs/Model/ScheduleResponse.md)
- [ScheduleSearchRequest](docs/Model/ScheduleSearchRequest.md)
- [ScheduleStatus](docs/Model/ScheduleStatus.md)
- [ScheduleType](docs/Model/ScheduleType.md)
- [ScheduleUpdateRequest](docs/Model/ScheduleUpdateRequest.md)
- [ScheduleUrlDeleteRequest](docs/Model/ScheduleUrlDeleteRequest.md)
- [ScheduleUrlDetailResponse](docs/Model/ScheduleUrlDetailResponse.md)
- [ScheduleUrlResponse](docs/Model/ScheduleUrlResponse.md)
- [ScheduleUrlSearchRequest](docs/Model/ScheduleUrlSearchRequest.md)
- [ScheduledPrompt](docs/Model/ScheduledPrompt.md)
- [ScheduledPromptCalendarOccurrence](docs/Model/ScheduledPromptCalendarOccurrence.md)
- [ScheduledPromptCalendarResponse](docs/Model/ScheduledPromptCalendarResponse.md)
- [ScheduledPromptCreateRequest](docs/Model/ScheduledPromptCreateRequest.md)
- [ScheduledPromptListResponse](docs/Model/ScheduledPromptListResponse.md)
- [ScheduledPromptRun](docs/Model/ScheduledPromptRun.md)
- [ScheduledPromptRunListResponse](docs/Model/ScheduledPromptRunListResponse.md)
- [ScheduledPromptStatus](docs/Model/ScheduledPromptStatus.md)
- [ScheduledPromptUpdateRequest](docs/Model/ScheduledPromptUpdateRequest.md)
- [ScopeSupport](docs/Model/ScopeSupport.md)
- [ScreenshotRequest](docs/Model/ScreenshotRequest.md)
- [ScreenshotResponse](docs/Model/ScreenshotResponse.md)
- [SearchLengthBand](docs/Model/SearchLengthBand.md)
- [SearchType](docs/Model/SearchType.md)
- [SegmentAxis](docs/Model/SegmentAxis.md)
- [SegmentRuleCombinator](docs/Model/SegmentRuleCombinator.md)
- [SegmentRuleOperator](docs/Model/SegmentRuleOperator.md)
- [SemanticCluster](docs/Model/SemanticCluster.md)
- [SemanticDomainLegendEntry](docs/Model/SemanticDomainLegendEntry.md)
- [SemanticEdge](docs/Model/SemanticEdge.md)
- [SemanticMapMeta](docs/Model/SemanticMapMeta.md)
- [SemanticMapRegenerateRequest](docs/Model/SemanticMapRegenerateRequest.md)
- [SemanticMapRegenerateResponse](docs/Model/SemanticMapRegenerateResponse.md)
- [SemanticMapResponse](docs/Model/SemanticMapResponse.md)
- [SemanticMapStatus](docs/Model/SemanticMapStatus.md)
- [SemanticMapStatusResponse](docs/Model/SemanticMapStatusResponse.md)
- [SemanticPoint](docs/Model/SemanticPoint.md)
- [SemanticPointType](docs/Model/SemanticPointType.md)
- [SemanticScatterDomainScore](docs/Model/SemanticScatterDomainScore.md)
- [SendAudiencePreviewRequest](docs/Model/SendAudiencePreviewRequest.md)
- [SendAudienceResponse](docs/Model/SendAudienceResponse.md)
- [SendDeliveryResponse](docs/Model/SendDeliveryResponse.md)
- [SendLaunchRequest](docs/Model/SendLaunchRequest.md)
- [SendLaunchResponse](docs/Model/SendLaunchResponse.md)
- [SendRecipientResponse](docs/Model/SendRecipientResponse.md)
- [SendSkippedResponse](docs/Model/SendSkippedResponse.md)
- [SendSummaryResponse](docs/Model/SendSummaryResponse.md)
- [SequenceStepRequest](docs/Model/SequenceStepRequest.md)
- [SequenceStepResponse](docs/Model/SequenceStepResponse.md)
- [SerpSearchRequest](docs/Model/SerpSearchRequest.md)
- [SerpSearchRequests](docs/Model/SerpSearchRequests.md)
- [SerpVolumeRequest](docs/Model/SerpVolumeRequest.md)
- [SessionChartsRequest](docs/Model/SessionChartsRequest.md)
- [SessionChartsRequestPagination](docs/Model/SessionChartsRequestPagination.md)
- [SessionImprovementAnnotation](docs/Model/SessionImprovementAnnotation.md)
- [ShopLocaleSchema](docs/Model/ShopLocaleSchema.md)
- [ShopRedactPayload](docs/Model/ShopRedactPayload.md)
- [ShopifyIntegrationResponse](docs/Model/ShopifyIntegrationResponse.md)
- [ShoppingPlacement](docs/Model/ShoppingPlacement.md)
- [SiteAuditAnchorAlignmentResponse](docs/Model/SiteAuditAnchorAlignmentResponse.md)
- [SiteAuditAnchorTargetSchema](docs/Model/SiteAuditAnchorTargetSchema.md)
- [SiteAuditAnchorTermSchema](docs/Model/SiteAuditAnchorTermSchema.md)
- [SiteAuditAnchorTextsResponse](docs/Model/SiteAuditAnchorTextsResponse.md)
- [SiteAuditAnchorThemeSchema](docs/Model/SiteAuditAnchorThemeSchema.md)
- [SiteAuditConfirmRequest](docs/Model/SiteAuditConfirmRequest.md)
- [SiteAuditCorrelationSchema](docs/Model/SiteAuditCorrelationSchema.md)
- [SiteAuditDepthBandSchema](docs/Model/SiteAuditDepthBandSchema.md)
- [SiteAuditEquityBandSchema](docs/Model/SiteAuditEquityBandSchema.md)
- [SiteAuditInternalLinksResponse](docs/Model/SiteAuditInternalLinksResponse.md)
- [SiteAuditIssueCountSchema](docs/Model/SiteAuditIssueCountSchema.md)
- [SiteAuditIssuePageSchema](docs/Model/SiteAuditIssuePageSchema.md)
- [SiteAuditIssuesResponse](docs/Model/SiteAuditIssuesResponse.md)
- [SiteAuditLinkAttributeSchema](docs/Model/SiteAuditLinkAttributeSchema.md)
- [SiteAuditLinkDriftBandSchema](docs/Model/SiteAuditLinkDriftBandSchema.md)
- [SiteAuditLinkDriftPerformanceSchema](docs/Model/SiteAuditLinkDriftPerformanceSchema.md)
- [SiteAuditLinkOpportunitySchema](docs/Model/SiteAuditLinkOpportunitySchema.md)
- [SiteAuditLinkPointSchema](docs/Model/SiteAuditLinkPointSchema.md)
- [SiteAuditLinkSchema](docs/Model/SiteAuditLinkSchema.md)
- [SiteAuditLinksResponse](docs/Model/SiteAuditLinksResponse.md)
- [SiteAuditLivePageSchema](docs/Model/SiteAuditLivePageSchema.md)
- [SiteAuditLiveResponse](docs/Model/SiteAuditLiveResponse.md)
- [SiteAuditOutboundDomainSchema](docs/Model/SiteAuditOutboundDomainSchema.md)
- [SiteAuditOutboundDomainsResponse](docs/Model/SiteAuditOutboundDomainsResponse.md)
- [SiteAuditOverviewResponse](docs/Model/SiteAuditOverviewResponse.md)
- [SiteAuditPageSchema](docs/Model/SiteAuditPageSchema.md)
- [SiteAuditPagesResponse](docs/Model/SiteAuditPagesResponse.md)
- [SiteAuditParamsSchema](docs/Model/SiteAuditParamsSchema.md)
- [SiteAuditPlacementCountSchema](docs/Model/SiteAuditPlacementCountSchema.md)
- [SiteAuditQuoteRequest](docs/Model/SiteAuditQuoteRequest.md)
- [SiteAuditQuoteResponse](docs/Model/SiteAuditQuoteResponse.md)
- [SiteAuditResponseBucketSchema](docs/Model/SiteAuditResponseBucketSchema.md)
- [SiteAuditResponseTimesResponse](docs/Model/SiteAuditResponseTimesResponse.md)
- [SiteAuditRuleLinkDriftBandSchema](docs/Model/SiteAuditRuleLinkDriftBandSchema.md)
- [SiteAuditRuleLinkDriftResponse](docs/Model/SiteAuditRuleLinkDriftResponse.md)
- [SiteAuditRuleLinkSchema](docs/Model/SiteAuditRuleLinkSchema.md)
- [SiteAuditRuleLinkTrafficCellSchema](docs/Model/SiteAuditRuleLinkTrafficCellSchema.md)
- [SiteAuditRuleLinksResponse](docs/Model/SiteAuditRuleLinksResponse.md)
- [SiteAuditRunSchema](docs/Model/SiteAuditRunSchema.md)
- [SiteAuditRunsResponse](docs/Model/SiteAuditRunsResponse.md)
- [SiteAuditSignalCorrelationSchema](docs/Model/SiteAuditSignalCorrelationSchema.md)
- [SiteAuditSignalCorrelationsResponse](docs/Model/SiteAuditSignalCorrelationsResponse.md)
- [SiteAuditSignalPageSchema](docs/Model/SiteAuditSignalPageSchema.md)
- [SiteAuditSignalPagesResponse](docs/Model/SiteAuditSignalPagesResponse.md)
- [SiteAuditSitemapDiscoveryResponse](docs/Model/SiteAuditSitemapDiscoveryResponse.md)
- [SiteAuditSitemapFileSchema](docs/Model/SiteAuditSitemapFileSchema.md)
- [SiteAuditSitemapReadRequest](docs/Model/SiteAuditSitemapReadRequest.md)
- [SiteAuditStopResponse](docs/Model/SiteAuditStopResponse.md)
- [SiteAuditTermSchema](docs/Model/SiteAuditTermSchema.md)
- [SiteAuditVocabularyResponse](docs/Model/SiteAuditVocabularyResponse.md)
- [SiteAuditVocabularyTermSchema](docs/Model/SiteAuditVocabularyTermSchema.md)
- [SiteHealthBotAccessSchema](docs/Model/SiteHealthBotAccessSchema.md)
- [SiteHealthCheckSchema](docs/Model/SiteHealthCheckSchema.md)
- [SiteHealthCruxSchema](docs/Model/SiteHealthCruxSchema.md)
- [SiteHealthFixSchema](docs/Model/SiteHealthFixSchema.md)
- [SiteHealthLlmsTxtSchema](docs/Model/SiteHealthLlmsTxtSchema.md)
- [SiteHealthPageSchema](docs/Model/SiteHealthPageSchema.md)
- [SiteHealthPillarScoreSchema](docs/Model/SiteHealthPillarScoreSchema.md)
- [SiteHealthReportSchema](docs/Model/SiteHealthReportSchema.md)
- [SiteHealthRobotsSchema](docs/Model/SiteHealthRobotsSchema.md)
- [SiteHealthSitemapSchema](docs/Model/SiteHealthSitemapSchema.md)
- [SiteHealthSitemapSectionSchema](docs/Model/SiteHealthSitemapSectionSchema.md)
- [SiteOperatorPolarity](docs/Model/SiteOperatorPolarity.md)
- [SitemapTreeNode](docs/Model/SitemapTreeNode.md)
- [SlaTargetPct](docs/Model/SlaTargetPct.md)
- [SlackChannelResponse](docs/Model/SlackChannelResponse.md)
- [SlackWorkspaceResponse](docs/Model/SlackWorkspaceResponse.md)
- [SmtpEncryption](docs/Model/SmtpEncryption.md)
- [SortDirection](docs/Model/SortDirection.md)
- [Source](docs/Model/Source.md)
- [SourceMetricsState](docs/Model/SourceMetricsState.md)
- [SourceOverviewResponse](docs/Model/SourceOverviewResponse.md)
- [SourceRefSchema](docs/Model/SourceRefSchema.md)
- [SourceType](docs/Model/SourceType.md)
- [StartDate](docs/Model/StartDate.md)
- [StatusFilter](docs/Model/StatusFilter.md)
- [StatusPageCreateRequest](docs/Model/StatusPageCreateRequest.md)
- [StatusPageListResponse](docs/Model/StatusPageListResponse.md)
- [StatusPageSchema](docs/Model/StatusPageSchema.md)
- [StatusPageSubscriberListResponse](docs/Model/StatusPageSubscriberListResponse.md)
- [StatusPageSubscriberSchema](docs/Model/StatusPageSubscriberSchema.md)
- [StatusPageUpdateRequest](docs/Model/StatusPageUpdateRequest.md)
- [StrikingDistanceAction](docs/Model/StrikingDistanceAction.md)
- [StrikingDistanceEffort](docs/Model/StrikingDistanceEffort.md)
- [StrikingDistanceSort](docs/Model/StrikingDistanceSort.md)
- [StrikingDistanceValueSource](docs/Model/StrikingDistanceValueSource.md)
- [SubscriptionPlan](docs/Model/SubscriptionPlan.md)
- [SuggestionResponse](docs/Model/SuggestionResponse.md)
- [SuggestionStatus](docs/Model/SuggestionStatus.md)
- [SummedValue](docs/Model/SummedValue.md)
- [SwapShareSchema](docs/Model/SwapShareSchema.md)
- [SystemMessageMetadata](docs/Model/SystemMessageMetadata.md)
- [TagCreateRequest](docs/Model/TagCreateRequest.md)
- [TagFilter](docs/Model/TagFilter.md)
- [TagResponse](docs/Model/TagResponse.md)
- [TagSearchRequest](docs/Model/TagSearchRequest.md)
- [TagUpdateRequest](docs/Model/TagUpdateRequest.md)
- [Tags](docs/Model/Tags.md)
- [TaskResponse](docs/Model/TaskResponse.md)
- [TaskStatus](docs/Model/TaskStatus.md)
- [TeamPreview](docs/Model/TeamPreview.md)
- [TechnicalHealthResponse](docs/Model/TechnicalHealthResponse.md)
- [TechnicalHealthSchema](docs/Model/TechnicalHealthSchema.md)
- [TermFilter](docs/Model/TermFilter.md)
- [TermsFilter](docs/Model/TermsFilter.md)
- [TlsCertificateSchema](docs/Model/TlsCertificateSchema.md)
- [TodoItem](docs/Model/TodoItem.md)
- [ToolCallFeedbackResponse](docs/Model/ToolCallFeedbackResponse.md)
- [ToolFeedback](docs/Model/ToolFeedback.md)
- [TotalFeedback](docs/Model/TotalFeedback.md)
- [TradeOutcome](docs/Model/TradeOutcome.md)
- [TrafficPoint](docs/Model/TrafficPoint.md)
- [TrailingSlashStyle](docs/Model/TrailingSlashStyle.md)
- [TransactionType](docs/Model/TransactionType.md)
- [TranscriptTaskRequest](docs/Model/TranscriptTaskRequest.md)
- [TranslationGapSchema](docs/Model/TranslationGapSchema.md)
- [TranslationGapsResponse](docs/Model/TranslationGapsResponse.md)
- [TrendDirection](docs/Model/TrendDirection.md)
- [TriggerResponse](docs/Model/TriggerResponse.md)
- [TriggerType](docs/Model/TriggerType.md)
- [UiElementAssistantRequest](docs/Model/UiElementAssistantRequest.md)
- [UiElementAssistantVariable](docs/Model/UiElementAssistantVariable.md)
- [UptimeAlertChannelRequest](docs/Model/UptimeAlertChannelRequest.md)
- [UptimeAlertChannelSchema](docs/Model/UptimeAlertChannelSchema.md)
- [UptimeAlertChannelTestRequest](docs/Model/UptimeAlertChannelTestRequest.md)
- [UptimeBadgeResponse](docs/Model/UptimeBadgeResponse.md)
- [UptimeCheckCountsResponse](docs/Model/UptimeCheckCountsResponse.md)
- [UptimeDailyStatusResponse](docs/Model/UptimeDailyStatusResponse.md)
- [UptimeDayOverviewResponse](docs/Model/UptimeDayOverviewResponse.md)
- [UptimeDayStatusSchema](docs/Model/UptimeDayStatusSchema.md)
- [UptimeHeartbeatCreateRequest](docs/Model/UptimeHeartbeatCreateRequest.md)
- [UptimeHeartbeatListResponse](docs/Model/UptimeHeartbeatListResponse.md)
- [UptimeHeartbeatSchema](docs/Model/UptimeHeartbeatSchema.md)
- [UptimeHeartbeatUpdateRequest](docs/Model/UptimeHeartbeatUpdateRequest.md)
- [UptimeIncidentCommentRequest](docs/Model/UptimeIncidentCommentRequest.md)
- [UptimeIncidentSchema](docs/Model/UptimeIncidentSchema.md)
- [UptimeIncidentsResponse](docs/Model/UptimeIncidentsResponse.md)
- [UptimeIntervalStatusSchema](docs/Model/UptimeIntervalStatusSchema.md)
- [UptimeIntradayStatusResponse](docs/Model/UptimeIntradayStatusResponse.md)
- [UptimeMaintenanceWindowCreateRequest](docs/Model/UptimeMaintenanceWindowCreateRequest.md)
- [UptimeMaintenanceWindowListResponse](docs/Model/UptimeMaintenanceWindowListResponse.md)
- [UptimeMaintenanceWindowSchema](docs/Model/UptimeMaintenanceWindowSchema.md)
- [UptimeMaintenanceWindowUpdateRequest](docs/Model/UptimeMaintenanceWindowUpdateRequest.md)
- [UptimeMonitorCreateRequest](docs/Model/UptimeMonitorCreateRequest.md)
- [UptimeMonitorListResponse](docs/Model/UptimeMonitorListResponse.md)
- [UptimeMonitorSchema](docs/Model/UptimeMonitorSchema.md)
- [UptimeMonitorUpdateRequest](docs/Model/UptimeMonitorUpdateRequest.md)
- [UptimeOverviewResponse](docs/Model/UptimeOverviewResponse.md)
- [UptimeSlaReportMonitorSchema](docs/Model/UptimeSlaReportMonitorSchema.md)
- [UptimeSlaReportResponse](docs/Model/UptimeSlaReportResponse.md)
- [UptimeSummariesResponse](docs/Model/UptimeSummariesResponse.md)
- [UptimeSummarySchema](docs/Model/UptimeSummarySchema.md)
- [UptimeTimeseriesPointSchema](docs/Model/UptimeTimeseriesPointSchema.md)
- [UptimeTimeseriesResponse](docs/Model/UptimeTimeseriesResponse.md)
- [UptimeTransactionAssertRequest](docs/Model/UptimeTransactionAssertRequest.md)
- [UptimeTransactionExtractRequest](docs/Model/UptimeTransactionExtractRequest.md)
- [UptimeTransactionStepRequest](docs/Model/UptimeTransactionStepRequest.md)
- [UrlScreenshotResponse](docs/Model/UrlScreenshotResponse.md)
- [UserDocumentStatus](docs/Model/UserDocumentStatus.md)
- [UserResponse](docs/Model/UserResponse.md)
- [UserSearchResultResponse](docs/Model/UserSearchResultResponse.md)
- [V3ExclusiveGroupResponse](docs/Model/V3ExclusiveGroupResponse.md)
- [V3ToolListResponse](docs/Model/V3ToolListResponse.md)
- [V3ToolParameterResponse](docs/Model/V3ToolParameterResponse.md)
- [V3ToolResponse](docs/Model/V3ToolResponse.md)
- [ValidationError](docs/Model/ValidationError.md)
- [ValidationErrorLocInner](docs/Model/ValidationErrorLocInner.md)
- [Value](docs/Model/Value.md)
- [Value1](docs/Model/Value1.md)
- [Value2](docs/Model/Value2.md)
- [Value2AnyOfInner](docs/Model/Value2AnyOfInner.md)
- [Value3](docs/Model/Value3.md)
- [ValueBasis](docs/Model/ValueBasis.md)
- [ValueSource](docs/Model/ValueSource.md)
- [VectorDocumentResponse](docs/Model/VectorDocumentResponse.md)
- [VectorDocumentType](docs/Model/VectorDocumentType.md)
- [VectorDocumentsTaskResponse](docs/Model/VectorDocumentsTaskResponse.md)
- [VimeoUploadRequest](docs/Model/VimeoUploadRequest.md)
- [VimeoUploadResponse](docs/Model/VimeoUploadResponse.md)
- [WarehousePlatform](docs/Model/WarehousePlatform.md)
- [WaterfallAltitude](docs/Model/WaterfallAltitude.md)
- [WaterfallBucket](docs/Model/WaterfallBucket.md)
- [WaterfallWarning](docs/Model/WaterfallWarning.md)
- [WatermarkFindingSchema](docs/Model/WatermarkFindingSchema.md)
- [WeatherAttribute](docs/Model/WeatherAttribute.md)
- [WeatherBucket](docs/Model/WeatherBucket.md)
- [WebMcpToolSchema](docs/Model/WebMcpToolSchema.md)
- [WebVitalsSensitivityMetricResponse](docs/Model/WebVitalsSensitivityMetricResponse.md)
- [WebVitalsSensitivityResponse](docs/Model/WebVitalsSensitivityResponse.md)
- [WebhookTriggerRotateRequest](docs/Model/WebhookTriggerRotateRequest.md)
- [WebhookTriggerUrlResponse](docs/Model/WebhookTriggerUrlResponse.md)
- [WindowMeasurementSchema](docs/Model/WindowMeasurementSchema.md)
- [WindowPreset](docs/Model/WindowPreset.md)
- [WindowStatus](docs/Model/WindowStatus.md)
- [WinningPassageSchema](docs/Model/WinningPassageSchema.md)
- [WixMemberResponse](docs/Model/WixMemberResponse.md)
- [WixMembersResponse](docs/Model/WixMembersResponse.md)
- [WordPressCategoryResponse](docs/Model/WordPressCategoryResponse.md)
- [WordPressSiteResponse](docs/Model/WordPressSiteResponse.md)
- [WordPressTagsResponse](docs/Model/WordPressTagsResponse.md)
- [WorkspaceCreateRequest](docs/Model/WorkspaceCreateRequest.md)
- [WorkspaceCreditAlertThresholdRequest](docs/Model/WorkspaceCreditAlertThresholdRequest.md)
- [WorkspaceCreditLimitRequest](docs/Model/WorkspaceCreditLimitRequest.md)
- [WorkspaceInvitationAcceptResponse](docs/Model/WorkspaceInvitationAcceptResponse.md)
- [WorkspaceInvitationKind](docs/Model/WorkspaceInvitationKind.md)
- [WorkspaceInvitationResponse](docs/Model/WorkspaceInvitationResponse.md)
- [WorkspaceModelBulkDeleteRequest](docs/Model/WorkspaceModelBulkDeleteRequest.md)
- [WorkspaceModelConfigEntry](docs/Model/WorkspaceModelConfigEntry.md)
- [WorkspaceModelCreateRequest](docs/Model/WorkspaceModelCreateRequest.md)
- [WorkspaceModelResponse](docs/Model/WorkspaceModelResponse.md)
- [WorkspaceModelSearchRequest](docs/Model/WorkspaceModelSearchRequest.md)
- [WorkspaceModelUpdateRequest](docs/Model/WorkspaceModelUpdateRequest.md)
- [WorkspaceOptionResponse](docs/Model/WorkspaceOptionResponse.md)
- [WorkspaceOverviewItemResponse](docs/Model/WorkspaceOverviewItemResponse.md)
- [WorkspaceOverviewPeriod](docs/Model/WorkspaceOverviewPeriod.md)
- [WorkspaceOverviewTotalsResponse](docs/Model/WorkspaceOverviewTotalsResponse.md)
- [WorkspaceQueueSummaryResponse](docs/Model/WorkspaceQueueSummaryResponse.md)
- [WorkspaceResponse](docs/Model/WorkspaceResponse.md)
- [WorkspaceRole](docs/Model/WorkspaceRole.md)
- [WorkspaceSearchRequest](docs/Model/WorkspaceSearchRequest.md)
- [WorkspaceUpdateRequest](docs/Model/WorkspaceUpdateRequest.md)
- [WorkspaceUserCreateRequest](docs/Model/WorkspaceUserCreateRequest.md)
- [WorkspaceUserResponse](docs/Model/WorkspaceUserResponse.md)
- [WorkspaceUserUpdateRequest](docs/Model/WorkspaceUserUpdateRequest.md)
- [WorkspaceUsersSearchRequest](docs/Model/WorkspaceUsersSearchRequest.md)
- [YoutubeContent](docs/Model/YoutubeContent.md)
- [YoutubeTranscriptRequest](docs/Model/YoutubeTranscriptRequest.md)
- [YoutubeTranscriptResponse](docs/Model/YoutubeTranscriptResponse.md)
- [YoyMeasurementSchema](docs/Model/YoyMeasurementSchema.md)
- [YoyStatus](docs/Model/YoyStatus.md)
- [ZendeskKBCategoryResponse](docs/Model/ZendeskKBCategoryResponse.md)
- [ZendeskKBLabelResponse](docs/Model/ZendeskKBLabelResponse.md)
- [ZendeskKBLocalesResponse](docs/Model/ZendeskKBLocalesResponse.md)
- [ZendeskKBSectionResponse](docs/Model/ZendeskKBSectionResponse.md)

## Authorization

Authentication schemes defined for the API:
### APIKeyHeader

- **Type**: API key
- **API key parameter name**: Api-Key
- **Location**: HTTP header


### HTTPBearer

- **Type**: Bearer authentication

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `2.0.0`
    - Package version: `4.1.0`
    - Generator version: `7.14.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
