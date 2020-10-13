### 如何导入头文件
- 手动导入的话

  项目会启动混编，系统会自动生成一个`target-Swfit.h`的类(`target`为你的项目名字)，在需要使用的地方添加`#import "target-Swift.h"`即可
- 非手动导入的话

  1.`Podfile` 中需要添加 `use_frameworks!`
  
  2.在需要使用的地方添加 `#import <ZLPhotoBrowser/ZLPhotoBrowser-Swift.h>`

> 由于`ZLPhotoConfiguration`中单例方法名`default`与`oc`关键字冲突，所以不能使用点语法调用，必须使用`[ZLPhotoConfiguration default]`进行调用

#### ZLPhotoConfiguration
该类为框架配置类，可根据自己需要对各个参数进行配置
```objc
// example
[ZLPhotoConfiguration default].allowSelectVideo = NO;
```

#### ZLPhotoThemeColorDeploy
该类为框架各个控件颜色配置类，可根据自己需要进行自定义
```objc
// example
[ZLPhotoConfiguration default].themeColorDeploy.thumbnailBgColor = UIColor.blackColor;
```

#### 快速选择
```objc
ZLPhotoPreviewSheet *ps = [[ZLPhotoPreviewSheet alloc] initWithSelectedAssets:@[]];
ps.selectImageBlock = ^(NSArray<UIImage *> * _Nonnull images, NSArray<PHAsset *> * _Nonnull assets, BOOL isOriginal) {
    // your code
};
[ps showPreviewWithAnimate:YES sender:self];
``` 

#### 直接进入相册选择
```objc
ZLPhotoPreviewSheet *ps = [[ZLPhotoPreviewSheet alloc] initWithSelectedAssets:@[]];
ps.selectImageBlock = ^(NSArray<UIImage *> * _Nonnull images, NSArray<PHAsset *> * _Nonnull assets, BOOL isOriginal) {
    // your code
};
[ps showPhotoLibraryWithSender:self];
``` 

#### 调用自定义相机
```objc
let camera = ZLCustomCamera()
camera.takeDoneBlock = { [weak self] (image, videoUrl) in
    // your code
}
[self showDetailViewController:camera sender:nil];
``` 

#### 调用编辑图片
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

#### 自定义滤镜
```objc
@interface CustomFilter : NSObject

+ (UIImage *)filterMethod:(UIImage *)image;

@end

@implementation CustomFilter

+ (UIImage *)filterMethod:(UIImage *)image
{
    // 1.创建滤镜
    // 2.对image进行处理
    // 3.返回处理后的图片
}

@end

ZLFilter *filter = [[ZLFilter alloc] initWithName:@"custom" applier:^UIImage * _Nonnull(UIImage * _Nonnull image) {
    return [CustomFilter filterMethod:image];
}];
[ZLPhotoConfiguration default].filters = @[filter];
```

#### 调用编辑视频
```objc
// 编辑本地视频
NSURL *fileUrl = [NSURL fileURLWithPath:@"filePath"];
AVAsset *avAsset = [AVAsset assetWithURL:fileUrl];
ZLEditVideoViewController *editVC = [[ZLEditVideoViewController alloc] initWithAvAsset:avAsset animateDismiss:YES];
editVC.editFinishBlock = ^(NSURL * _Nonnull url) {
    // your code
};
editVC.modalPresentationStyle = UIModalPresentationFullScreen;
[vc showDetailViewController:editVC sender:nil];
``` 

#### 自定义图片资源
```objc
// 与图片名字保持一致即可
[ZLPhotoConfiguration default].customImageNames = @[@"zl_btn_selected"];
``` 

#### 自定义文案
```objc
[ZLPhotoConfiguration default].customLanguageKeyValue_objc = @[@"previewCamera": @"拍照"];
``` 

#### 支持light/dark mode颜色定义示例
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