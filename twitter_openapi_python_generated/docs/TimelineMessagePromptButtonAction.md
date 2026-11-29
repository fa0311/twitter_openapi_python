# TimelineMessagePromptButtonAction


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**client_event_info** | [**CtaClientEventInfo**](CtaClientEventInfo.md) |  | [optional] 
**dismiss_on_click** | **bool** |  | 
**on_click_callbacks** | [**List[Callback]**](Callback.md) |  | [optional] 
**url** | **str** |  | 

## Example

```python
from twitter_openapi_python_generated.models.timeline_message_prompt_button_action import TimelineMessagePromptButtonAction

# TODO update the JSON string below
json = "{}"
# create an instance of TimelineMessagePromptButtonAction from a JSON string
timeline_message_prompt_button_action_instance = TimelineMessagePromptButtonAction.from_json(json)
# print the JSON string representation of the object
print(TimelineMessagePromptButtonAction.to_json())

# convert the object into a dict
timeline_message_prompt_button_action_dict = timeline_message_prompt_button_action_instance.to_dict()
# create an instance of TimelineMessagePromptButtonAction from a dict
timeline_message_prompt_button_action_from_dict = TimelineMessagePromptButtonAction.from_dict(timeline_message_prompt_button_action_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


