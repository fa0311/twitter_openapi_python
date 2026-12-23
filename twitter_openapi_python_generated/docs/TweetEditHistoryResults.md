# TweetEditHistoryResults


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**result** | [**TweetEditHistoryResult**](TweetEditHistoryResult.md) |  | [optional] 

## Example

```python
from twitter_openapi_python_generated.models.tweet_edit_history_results import TweetEditHistoryResults

# TODO update the JSON string below
json = "{}"
# create an instance of TweetEditHistoryResults from a JSON string
tweet_edit_history_results_instance = TweetEditHistoryResults.from_json(json)
# print the JSON string representation of the object
print(TweetEditHistoryResults.to_json())

# convert the object into a dict
tweet_edit_history_results_dict = tweet_edit_history_results_instance.to_dict()
# create an instance of TweetEditHistoryResults from a dict
tweet_edit_history_results_from_dict = TweetEditHistoryResults.from_dict(tweet_edit_history_results_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


