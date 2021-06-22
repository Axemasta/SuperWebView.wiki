There are platform specific configurations available to further customise the behaviour of the native control.

## Android

> There are no android specific configurations

## iOS

| Property             | Description                                  | Native Property                                                                                                       |
|----------------------|----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| SetAllowsLinkPreview | Determines whether site previews are allowed (when long touching links) | [`WKWebView.AllowsLinkPreview`](https://developer.apple.com/documentation/webkit/wkwebview/1415000-allowslinkpreview) |

## Usage

These platform configurations are referenced in the normal forms way:

```csharp
superWebView.On<Xamarin.Forms.PlatformConfiguration.iOS>()
                .SetAllowsLinkPreview(false);
```