
アプリクラッシュ時、毎度デバッグで困るのが、
main.m(UIApplicationMain)で止まってしまうケースや
GCDで別スレッド呼び出し中のクラッシュかと思います(スタックトレースで呼び出し元まで辿れない)

どんなメソッドが、どんなタイミングで呼び出されたのか
ブレイクポイントやログ出力にて確認するのもいいですが、
もっと可視化したいと思い作ってみました。

プロジェクトにある全メソッドの先頭に、ログを埋め込みます。
ログによりファイル名やクラス名が分かります。

<sampleClass>
1 -(void)sampleMethod {
2     label.text = @"hoge";
3 }

↓↓↓本シェル実施↓↓↓

<sampleClass>
1 -(void)sampleMethod {
2     NSLog(@"DEBUG : %s:%d", __PRETTY_FUNCTION__,__LINE__);
3     label.text = @"hoge";
4 }

実行すると...
DEBUG: -[sampleClass sampleMethod:]:2"
というログを吐き出します（クラス名、メソッド名と行数）
これでクラッシュしたタイミングを可視化可能です。

もちろん、規模が大きくなるとログが大量に出ます。
重要なログが埋もれてしまうし、実行速度にも影響しますので、

1 -(void)sampleMethod {
2     #ifdef METHOD_TRACE_LOG
3        NSLog(@"DEBUG: %s:%d", __PRETTY_FUNCTION__,__LINE__);
4    #endif
5     label.text = @"hoge";
6 }

とマクロでログを無効化できるようにもしています。

そのうえで.pchファイルに
#define METHOD_TRACE_LOG
を追加すれば、プロジェクトファイル全体でログ有効
消せばログ出力も終わります。

もしくはBuild Settingのpreprocessor macrosに
DebugだけにMETHOD_TRACE_LOGを定義するのも良いかと思います
(Release時にログが無効化)
