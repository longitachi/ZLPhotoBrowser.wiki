
#### ZLPhotoConfiguration
This class is a configuration class for framework, you can configure each parameter according to your needs.
```swift
// example
ZLPhotoConfiguration.default().allowSelectVideo = false
```

#### ZLPhotoThemeColorDeploy
This class is a color configuration class for framework, you can configure each parameter according to your needs.
```swift
// example
ZLPhotoConfiguration.default().themeColorDeploy.thumbnailBgColor = .black
```

#### Preview selection
```swift
let ps = ZLPhotoPreviewSheet()
ps.selectImageBlock = { [weak self] (images, assets, isOriginal) in
    // your code
}
ps.showPreview(animate: true, sender: self)
``` 

#### Library selection
```swift
let ps = ZLPhotoPreviewSheet()
ps.selectImageBlock = { [weak self] (images, assets, isOriginal) in
    // your code
}
ps.showPhotoLibrary(sender: self)
``` 

#### Use custom camera
```swift
let camera = ZLCustomCamera()
camera.takeDoneBlock = { [weak self] (image, videoUrl) in
    // your code
}
self.showDetailViewController(camera, sender: nil)
``` 

#### Use image editor
```swift
// config edit tools
ZLPhotoConfiguration.default().editImageTools = [.draw, .clip, .mosaic]
// config crop ratios
ZLPhotoConfiguration.default().editImageClipRatios = [.custom, .wh1x1, .wh3x4, .wh16x9, ZLImageClipRatio(title: "1 : 2", whRatio: 1 / 2)]

let editVC = ZLEditImageViewController(image: image)
editVC.editFinishBlock = { [weak self] (image) in
    // your code
}
editVC.modalPresentationStyle = .fullScreen
self.showDetailViewController(editVC, sender: nil)
``` 

#### Customize filter
```swift
class CustomFilter {

    class func filterMethod(image: UIImage) -> UIImage {
        // 1. create filter.
        // 2. process the image.
        // 3. return the processed picture.
    }

}

ZLPhotoConfiguration.default().filters = [ZLFilter(name: "custom", applier: CustomFilter.filterMethod)]
```

#### Use video editor
```swift
// edit local file.
let fileUrl = URL(fileURLWithPath: "filePath")
let avAsset = AVAsset(url: fileUrl)
let editVC = ZLEditVideoViewController(avAsset: avAsset, animateDismiss: true)
editVC.editFinishBlock = { (url) in
    // your code
}
editVC.modalPresentationStyle = .fullScreen
self.showDetailViewController(editVC, sender: nil)
``` 

#### Customize image resource
```swift
// Need to be consistent with the framework image name.
ZLPhotoConfiguration.default().customImageNames = ["zl_btn_selected"]
``` 

#### Customize language
```swift
ZLPhotoConfiguration.default().customLanguageKeyValue = [.previewCamera: "Camera"]
``` 

#### Support light/dark mode
```swift
if #available(iOS 13.0, *) {
    ZLPhotoConfiguration.default().themeColorDeploy.thumbnailBgColor = UIColor.init(dynamicProvider: { (trait) -> UIColor in
        if trait.userInterfaceStyle == .dark {
            return .black
        } else {
            return .white
        }
    })
}
```
