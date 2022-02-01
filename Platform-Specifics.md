There are platform specific configurations available to further customise the behaviour of the native control.

## Android

| Property            | Description                                       | Native Property                                                                                                           |
|---------------------|---------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| SetHardeningEnabled | Determine whether the webview blocks file sharing | [`Webview.Settings.AllowFileAccess`](https://developer.android.com/reference/android/webkit/WebSettings#getAllowFileAccess()), [`Webview.Settings.AllowFileAccessFromFileURLs`](https://developer.android.com/reference/android/webkit/WebSettings#getAllowFileAccessFromFileURLs()), [`Webview.Settings.AllowContentAccess`](https://developer.android.com/reference/android/webkit/WebSettings#getAllowContentAccess()) |

## iOS

| Property             | Description                                  | Native Property                                                                                                       |
|----------------------|----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| SetAllowsLinkPreview | Determines whether site previews are allowed (when long touching links) | [`WKWebView.AllowsLinkPreview`](https://developer.apple.com/documentation/webkit/wkwebview/1415000-allowslinkpreview) |

### Usage

These platform configurations are referenced in the normal forms way:

```csharp
superWebView.On<Xamarin.Forms.PlatformConfiguration.iOS>()
    .SetAllowsLinkPreview(false);

superWebView.On<Xamarin.Forms.PlatformConfiguration.Android>()
    .SetHardeningEnabled(true);
```