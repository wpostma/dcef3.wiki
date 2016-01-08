# Delphi Chromium Embedded Framework (DCEF) Wiki

[DCEF Installation](DCEF Installation)

[DCEF Tutorial](DCEF Tutorial)

[DCEF Reference](DCEF Reference)

[Resources and Links](Resources and Links)


# What is DCEF?

The Delphi Chromium Embedded Framework (DCEF) is a Delphi Wrapper around the CEF (CHromium Embedded Framework), currently hosted at the cef [bitbucket site](https://bitbucket.org/chromiumembedded/cef/wiki/Home).

It allows you to embed the same basic web engine that is found inside Google-Chrome into your application.  The web engine itself when packaged as a standalone web-browser that does not have Google trademarks/copyrights attached, is often branded Chromium instead (for example you might see Chromium as a web browser choice on some open source Linux distributions such as Debian), and when you want to embed it into a C/C++ application you might use CEF directly, but if you want to embed it into Delphi it would help if there was a component that you could use that would simplify this. That is what DCEF is.  To understand DCEF it helps to know about what CEF is. 

For example, DCEF itself does not contain the rather large amount of binary runtime code for the CEF itself, which you will find is actually a set of DLLs that you must include with your application, along with the DCEF component.  Delphi developers who previously were using TWebBrowser might expect that no redistributable is required, but remember that TWebBrowser doesn't actually contain any implementation, it's a wrapper for the IShellDocView interfaces in Windows, which behind the scenes, is implemented by the same DLLs that implement the web content view inside internet explorer.  





