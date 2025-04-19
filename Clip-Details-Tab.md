**This feature is still experimental and should remain off for best performance.**

The Clip Details Tab displays all available data formats currently present in the clipboard.  
This includes text-based formats like **Text**, **UnicodeText**, and **System.String**, as well as image formats such as **System.Drawing.Bitmap**, **InteropBitmap**, and binary formats like **PNG (System.IO.MemoryStream)**.

![Clip Details Tab](https://github.com/GHoschar/GregsClipTool/blob/main/images/ClipDetails.png)

Each entry shows:
- The **data format name**
- The **.NET type** used to represent the data
- A preview or summary of the data's contents (where applicable)

This feature is primarily useful for developers, power users, or anyone debugging clipboard data.

> _Note: ClipTool only shows these values—it does not currently allow editing non-text formats. Some formats may contain large binary payloads (e.g., images), which can impact performance if this tab is enabled._
