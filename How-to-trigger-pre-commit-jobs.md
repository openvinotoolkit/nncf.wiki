Precommit tests will be automatically run after creating a Pull Request. If a commit is added to the pool request, the tests will start again. If there is a need to restart the tests for one of the backends, then you need to add a comment with the corresponding trigger phrase:
- pylint tests  `run pylint pre-commit tests`
- common and pytorch backend tests `run pytorch pre-commit tests`
- tensorflow backend tests `run tensorflow pre-commit tests`
- openvino backend tests `run openvino pre-commit tests`
- onnx backend tests `run onnx pre-commit tests`

You can specify several trigger phrases in one comment, for example:  
```
run pylint pre-commit tests
run pytorch pre-commit tests
run tensorflow pre-commit tests
run openvino pre-commit tests
run onnx pre-commit tests
```

If PR has only a `documentation` label, tests will be started and instantly marked as successful. For Draft PRs, all tests will be instantly marked as failed.  
When PR changed from draft to "Ready for review" tests won't be started automatically

> NOTE: The delay in running tests is normally up to 5 minutes. In some cases, it can take up to 30 minutes