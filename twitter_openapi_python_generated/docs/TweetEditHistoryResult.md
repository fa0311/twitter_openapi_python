# TweetEditHistoryResult


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**edit_history_timeline** | [**TimelineResult**](TimelineResult.md) |  | 

## Example

```python
from twitter_openapi_python_generated.models.tweet_edit_history_result import TweetEditHistoryResult

# TODO update the JSON string below
json = "{}"
# create an instance of TweetEditHistoryResult from a JSON string
tweet_edit_history_result_instance = TweetEditHistoryResult.from_json(json)
# print the JSON string representation of the object
print(TweetEditHistoryResult.to_json())

# convert the object into a dict
tweet_edit_history_result_dict = tweet_edit_history_result_instance.to_dict()
# create an instance of TweetEditHistoryResult from a dict
tweet_edit_history_result_from_dict = TweetEditHistoryResult.from_dict(tweet_edit_history_result_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


