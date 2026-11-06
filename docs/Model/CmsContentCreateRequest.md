# # CmsContentCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**post_type** | **string** | A post type slug from &#x60;cms_list_post_types&#x60;, e.g. post or page. |
**title** | **string** | The title. |
**body_markdown** | **string** | The body in markdown; images in it are uploaded to the CMS. |
**slug** | **string** |  | [optional]
**excerpt** | **string** |  | [optional]
**cover_image_url** | **string** |  | [optional]
**cover_image_alt** | **string** |  | [optional]
**tags** | **string[]** | Existing tag names. | [optional]
**categories** | **string[]** | Existing category names. | [optional]
**status** | **string** | draft (default) or publish. Publish only when the user asked. | [optional] [default to 'draft']

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
