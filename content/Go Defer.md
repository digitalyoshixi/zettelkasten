---
tags:
  - programming
  - go
---
A function to run after the current function finishes. Very useful for cleanup operations.
```go
func Run() (result error) {
	logger, err := logging.New(options.BuildTarget, config.Logs)
	if err != nil {
		logging.ReportInitializationFailure();
		return err;
	}
	defer logger.Close()
	// other logic
}
```