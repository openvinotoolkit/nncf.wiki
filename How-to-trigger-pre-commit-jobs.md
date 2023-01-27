Precommit tests will be automatically run after creating a PR or Draft PR. If a commit is added to the pool request, the tests will start again. If there is a need to restart the tests for one of the backends, then you need to add a comment with the corresponding trigger phrase:
- pylint tests  `run pylint pre-commit tests`
- common and pytorch backend tests `run pytorch pre-commit tests`
- tensorflow backend tests `run tensorflow pre-commit tests`
- openvino backend tests `run openvino pre-commit tests`
- onnx backend tests `run onnx pre-commit tests`

> NOTE: The delay in running tests is normally up to 5 minutes. In some cases, it can take up to 30 minutes