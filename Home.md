本文介绍了SDK内包含的一些播主跟观众之间的互动的功能。可以方便的跟用户沟通，收集观众的意愿等。

如果使用本页面的功能，请pod集成
```objective-c
pod 'MZCoreSDKLibrary','2.4.0' #盟主SDK的核心依赖库
pod 'MZMediaSDK','2.4.0' #盟主业务组件，如需使用业务请求功能，请添加此行代码
```

## 签到
### 集成签到UI
```objective-c
// 实例化签到View
_signView = [[MZSignView alloc] initWithSignInfo:self.playInfo.signInfo closeHandle:^(MZSignMethodType methodType, NSString * _Nonnull message) {
     switch (methodType) {
        case MZSignMethodTypeClose: {
            NSLog(@"点击了关闭按钮");
            break;
        }
        case MZSignMethodTypeSignIn: {
            NSLog(@"签到成功");
            break;
        }
        case MZSignMethodTypeLoadStart: {
            break;
        }
        case MZSignMethodTypeLoadFinish: {
            break;
        }
        case MZSignMethodTypeLoadFail: {
            break;
        }
        default:
            break;
    }
}];
// 展示签到界面
[self.signView showSignView:self.playInfo.signInfo.access_url];
```

## 投票
### 集成投票UI
```objective-c
// 实例化投票View
_voteView = [[MZVoteView alloc] initWithCloseHander:^{
    // 隐藏投票
    [weakSelf hideVoteView];
}];
// 展示投票
[self.voteView showWithChannelId:self.playInfo.channel_id ticketId:self.playInfo.ticket_id];
```

### 投票API
```
/**
 * 获取该活动的投票信息
 *
 * @param channelId 频道ID
 * @param ticketId 直播活动ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getVoteInfoWithChannelId:(NSString *)channelId ticketId:(NSString *)ticketId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;


/**
 * 获取该投票的所有选项
 *
 * @param voteId 该场投票的ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getVoteOptionWithVoteId:(NSString *)voteId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;


/**
 * 对该场投票进行投票操作
 *
 * @param ticketId 直播活动ID
 * @param voteId 该场投票的ID
 * @param optionId 选项ID，多选的话，每个选项的ID用逗号连接
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)goToVoteWithTicketId:(NSString *)ticketId voteId:(NSString *)voteId optionId:(NSString *)optionId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;
```

## 文档
- 文档功能是在直播过程中，播主可以在线给观众展示的文档内容。直播结束后，观众可以随时查看所有的文档，并且进行下载等操作。

- 通过本项目，可以方便的接入一套默认的文档UI，并再此基础上进行二次开发。也可以自定义文档UI，并使用文档的API进行使用。

### 集成文档UI
```objective-c
// 实例化文档界面
weakSelf.documentView = [[MZDocumentView alloc] initWithFrame:menuView.bounds isLive:(weakSelf.playInfo.status != 2) ? YES : NO channelID:weakSelf.playInfo.channel_id ticketID:weakSelf.playInfo.ticket_id];
// 直播状态下切换文档
[self.documentView changeDoucmentPage:msg.data.url documentName:msg.data.file_Name];
// 销毁文档
[self.documentView destory];
```

### 文档API
```
/**
 * 获取文档列表信息
 *
 * @param channelId 频道ID
 * @param ticketId 直播活动ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getDocumentListWithChannelId:(NSString *)channelId ticketId:(NSString *)ticketId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;

/**
 * 获取文档详情
 *
 * @param documentId 文档ID - 直播的时候文档ID为空
 * @param ticketId 直播活动ID
 * @param isLive 是否是直播
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getDocumentInfoWithDocumentId:(NSString *)documentId ticketId:(NSString *)ticketId isLive:(BOOL)isLive success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;

/**
 * 获取文档下载信息
 *
 * @param channelId 频道ID
 * @param ticketId 直播活动ID
 * @param documentId 文档ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getDocumentURLStringWithChannelId:(NSString *)channelId ticketId:(NSString *)ticketId documentId:(NSString *)documentId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;

/**
 * 获取我下载的文档列表
 *
 * @param offset 偏移
 * @param limit  请求个数
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getMyDocumentListWithOffset:(NSInteger)offset limit:(NSInteger)limit success:(void(^)(NSMutableArray *responseObject))success failure:(void(^)(NSError * error))failure;
```
