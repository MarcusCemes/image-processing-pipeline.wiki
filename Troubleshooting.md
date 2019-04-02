## Debugging

If you're not sure what's going on with the workers, RIB exposes several [debug](https://www.npmjs.com/package/debug) namespaces that you can tap into by setting the `DEBUG` environmental variable in your terminal. Each worker will be assigned to its own namespace in the form of `RIBWorker:x` where `x` is a number.

```
SET DEBUG="RIBWorker*"      // Command Prompt (Win)
$env:DEBUG = "RIBWorker*"  // PowerShell (Win)
export DEBUG="RIBWorker*"   // Bash (macOS + Linux)
```

It might be a good idea to make the main application less verbose, as not to overwrite the output.

When something fails, RIB tries its best to throw in a well-defined error code. Depending on where it happened, it will either be in the `errors.json` file (worker thread) or in the terminal and in the `IResult` response (main thread).

## General error codes

These are thrown by top-level code.

### E000 Bad config

The configuration was in an unexpected format, or the structure is not valid. See the configuration page (or the typescript typings) to see what a valid configuration object is.

## Preparation error codes

These are thrown by the preparation class before the workers get fired up.

### E100 General preparation error

A common error, a task failed while the program was preparing. This could be a problem with SHARP, no images were found, disk permissions, etc. More details about the error should be written to the terminal.

### E101 Fatal preparation error

An unexpected error was thrown during the preparation process. This is unusual and might be a problem with RIB or a required dependency.

### E102 Output not empty

The output folder probably contains important files, and you aborted the clean when prompted. Double-check that you're exporting to the right location!

### E103 No images

No images were found to process after scanning the input directories. RIB scans for image files based on their file extension, make sure they are named using the standard file extension format.

## Controller error codes

These are thrown by the controller class, which is in charge of handling worker threads.

### E300 Fatal controller error

An unexpected error was thrown inside of the controller. This is unusual and might be a problem with RIB or a required dependency.

## Worker errors

These are more detailed errors that are encountered by the worker thread. These won't affect the program execution but will appear in the export errors (`export.json`). If available more information will be appended to the error code inside of parenthesis.

### E200 Unknown error

Something very peculiar happened, and the top-level code received an error it does not understand. This should not be possible, open an issue.

### E201 Metadata error

The image metadata could not be read, it probably isn't a valid image, or is not supported by SHARP.

### E203 Resize error

An error was encountered when trying to resize the image streams. This an unusual error, check that your configuration respects the image format's constraints, or the image may be corrupted.

### E204 WebP error

An error was encountered while trying to create a WebP copy of the source image. The image may be corrupted.

### E205 Optimize error

An error was encountered while trying to optimize the fallback codec. The image may be corrupted.

### E206 Temporay file error

An error was encountered while trying to create and write to a temporary file in the output directory. Make sure you have correct file permissions for RIB to be able to export images.

### E207 Save error

An error was encountered while trying to commit the temporary file to its final destination. An unexpected file-system error may have been encountered.

### E208 Image already exists

An image with the same intended name already exists. Either use `force` to overwrite files, or enable `clean` to empty the output directory beforehand.

### E209 No streams error

No image streams were received by the `save` function. Your configuration may have been too restrictive, such as when disabling fallback images and exporting SVG images (vector images are not converted to WebP by default).

### E210 Job cancelled

A standard error. The queue was cancelled by the user before it could be fully processed.