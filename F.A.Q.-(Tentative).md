# Frequently Asked Questions
This is a tentative, anticipated list of issues/questions we've noted from our correspondences with memote users.

## How do I disable .yml creation when using memote with a git repository?

The automatic step of writing a .yml can take a long time for larger models and slow down the comfortable, fluent use of version controlling a model with git. It can be disabled by removing the pre-commit hook in the model repository. Navigate to this file `.git/hooks/pre-commit` in the repository folder. Either remove the file entirely or open it to comment out the last line (line 58) containing `main()`.