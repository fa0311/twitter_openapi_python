# TimelineSmartTag


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**typename** | [**TypeName**](TypeName.md) |  | 
**active** | **bool** |  | 
**item_type** | [**ContentItemType**](ContentItemType.md) |  | 
**rest_id** | **str** |  | 
**supports_ohlc** | **bool** |  | 
**theme_override** | **str** |  | [optional] 
**tradable_platforms** | **List[object]** |  | 

## Example

```python
from twitter_openapi_python_generated.models.timeline_smart_tag import TimelineSmartTag

# TODO update the JSON string below
json = "{}"
# create an instance of TimelineSmartTag from a JSON string
timeline_smart_tag_instance = TimelineSmartTag.from_json(json)
# print the JSON string representation of the object
print(TimelineSmartTag.to_json())

# convert the object into a dict
timeline_smart_tag_dict = timeline_smart_tag_instance.to_dict()
# create an instance of TimelineSmartTag from a dict
timeline_smart_tag_from_dict = TimelineSmartTag.from_dict(timeline_smart_tag_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


