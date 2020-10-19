### How to import header
- Manually

  The system will automatically generate a class of `target-Swfit.h` (`target` is your project name), add `#import "target-Swift.h"` where you need to use it.

- Others

  1. Need add `use_frameworks!` in `Podfile`.
  
  2. `#import <ZLPhotoBrowser/ZLPhotoBrowser-Swift.h>`.

> Because the singleton method name `default` in `ZLPhotoConfiguration` conflicts with the `oc` keyword, it cannot be called using dot syntax, and must be called with `[ZLPhotoConfiguration default]`.

#### ZLPhotoConfiguration
This class is a configuration class for framework, you can configure each parameter according to your needs.
```objc
// example
[ZLPhotoConfiguration default].allowSelectVideo = NO;
```

#### ZLPhotoThemeColorDeploy
This class is a color configuration class for framework, you can configure each parameter according to your needs.
```objc
// example
[ZLPhotoConfiguration default].themeColorDeploy.thumbnailBgColor = UIColor.blackColor;
```

#### Preview selection
```objc
ZLPhotoPreviewSheet *ps = [[ZLPhotoPreviewSheet alloc] initWithSelectedAssets:@[]];
ps.selectImageBlock = ^(NSArray<UIImage *> * _Nonnull images, NSArray<PHAsset *> * _Nonnull assets, BOOL isOriginal) {
    // your code
};
[ps showPreviewWithAnimate:YES sender:self];
``` 

#### Library selection
```objc
ZLPhotoPreviewSheet *ps = [[ZLPhotoPreviewSheet alloc] initWithSelectedAssets:@[]];
ps.selectImageBlock = ^(NSArray<UIImage *> * _Nonnull images, NSArray<PHAsset *> * _Nonnull assets, BOOL isOriginal) {
    // your code
};
[ps showPhotoLibraryWithSender:self];
``` 

#### Use custom camera
```objc
let camera = ZLCustomCamera()
camera.takeDoneBlock = { [weak self] (image, videoUrl) in
    // your code
}
[self showDetailViewController:camera sender:nil];
``` 

#### Use image editor
> 由于`swift`中`OptionSet`不支持`@objc`标识符，所以`oc`不能自定义裁剪工具
```objc
[ZLPhotoConfiguration default].editImageClipRatios = @[ZLImageClipRatio.custom, ZLImageClipRatio.wh1x1, ZLImageClipRatio.wh3x4, ZLImageClipRatio.wh16x9, [[ZLImageClipRatio alloc] initWithTitle:@"1 : 2" whRatio:1.0 / 2.0]];

ZLEditImageViewController *editVC = [[ZLEditImageViewController alloc] initWithImage:image editModel:nil];
editVC.editFinishBlock = ^(UIImage * _Nonnull image, ZLEditImageModel * _Nonnull editModel) {
    // your code
};
editVC.modalPresentationStyle = UIModalPresentationFullScreen;
[vc showDetailViewController:editVC sender:nil];
``` 

#### Customize filter
```objc
@interface CustomFilter : NSObject

+ (UIImage *)filterMethod:(UIImage *)image;

@end

@implementation CustomFilter

+ (UIImage *)filterMethod:(UIImage *)image
{
    // 1. create filter.
    // 2. process the image.
    // 3. return the processed picture.
}

@end

ZLFilter *filter = [[ZLFilter alloc] initWithName:@"custom" applier:^UIImage * _Nonnull(UIImage * _Nonnull image) {
    return [CustomFilter filterMethod:image];
}];
[ZLPhotoConfiguration default].filters = @[filter];
```

#### Use video editor
```objc
// edit local file.
NSURL *fileUrl = [NSURL fileURLWithPath:@"filePath"];
AVAsset *avAsset = [AVAsset assetWithURL:fileUrl];
ZLEditVideoViewController *editVC = [[ZLEditVideoViewController alloc] initWithAvAsset:avAsset animateDismiss:YES];
editVC.editFinishBlock = ^(NSURL * _Nonnull url) {
    // your code
};
editVC.modalPresentationStyle = UIModalPresentationFullScreen;
[vc showDetailViewController:editVC sender:nil];
``` 

#### Customize image resource
```objc
// Need to be consistent with the framework image name.
[ZLPhotoConfiguration default].customImageNames = @[@"zl_btn_selected"];
``` 

#### Customize language
```objc
[ZLPhotoConfiguration default].customLanguageKeyValue_objc = @[@"previewCamera": @"Camera"];
``` 

#### Support light/dark mode
```objc
if (@available(iOS 13.0, *)) {
    UIColor *thumbnailBgColor = [UIColor colorWithDynamicProvider:^UIColor * _Nonnull(UITraitCollection * _Nonnull traitCollection) {
        if (traitCollection.userInterfaceStyle == UIUserInterfaceStyleDark) {
            return UIColor.blackColor;
        } else {
            return UIColor.whiteColor;
        }
    }];
    [ZLPhotoConfiguration default].themeColorDeploy.thumbnailBgColor = thumbnailBgColor;
}
```