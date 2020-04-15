後学のために。

# 適当なタイミングで休憩を入れたい

タイムラインでの条件分岐ノードがサポートされてます。
https://www.jspsych.org/overview/timeline/#conditional-timelines

実装は、 https://github.com/kohske/KisojiOnline/blob/master/theme/VisualSearch/main.js#L154-L172 このあたりを参考に。

# 試行数を可変にしたい

途中で実験を打ち切るだけなら、
https://www.jspsych.org/core_library/jspsych-core/#end-the-experiment-if-a-particular-response-is-given
このあたりで行けるはず（未検証）。

ミュラーリヤーの極限法の場合は、最初はタイムライン上に1試行のみで、反応に応じて試行を増やす、ということをやっています。
https://github.com/kohske/KisojiOnline/blob/master/theme/Muller-lyer/main.js#L119-L181
の
https://github.com/kohske/KisojiOnline/blob/master/theme/Muller-lyer/main.js#L173-L179
で、系列終了ではない場合は`addNodeToEndOfTimeline()`末尾に挿入。
末尾以外の途中挿入はムリのようです。

しかし、たぶんもうちょっと賢いやり方がある。系列をブロックにしておいて、終了時に`jsPsych.endCurrentTimeline()`ブロック途中で打ち切る方が良さそうです。

https://www.jspsych.org/core_library/jspsych-core/#jspsychendcurrenttimeline

# データに独自の変数を追加したい

試行内の反応に合わせてデータ追加の場合は、`on_finish(data)`のなかで追加するhttps://github.com/kohske/KisojiOnline/blob/master/theme/VisualSearch/main.js#L110-L123
このあたり。

例えば https://github.com/kohske/KisojiOnline/blob/master/theme/VisualSearch/main.js#L111 では、`rt`（反応時間）は勝手に入るけど、小数点以下が長いので、丸めてます。

試行の定義の方で入れたい場合は、`data`プロパティに突っ込めばいい。
https://github.com/kohske/KisojiOnline/blob/master/theme/VisualSearch/main.js#L59-L63 ここでは、
`timeline_variable`の中のハッシュのキーと値（つまり実験条件）を入れてます。

# 不要な試行を外したい

デフォルトでは、すべての試行が記録に残ります。教示の画面とか、ブランク画面とか、固視点画面とかも。
もっといいやり方があるかもしれませんが、残すべき試行の中で`data: record = 1`とかしておいて、
実験終了時に`filter()`でそれ以外を外すようにしています。

https://github.com/kohske/KisojiOnline/blob/master/theme/VisualSearch/main.js#L113
ここは`on_finish()`で入れてますが、試行定義の方で入れたほうがわかりやすい。

https://github.com/kohske/KisojiOnline/blob/master/theme/VisualSearch/main.js#L186
これでフィルター。

# 画像などメディアの先読み

実験のなかで画像など使う場合には、試行ごとに読み込んでいると読み込み遅延が発生するので、先読みしておいたほうがいいです。

`init()`の中で、`preload_*`で、メディアのパスの配列を渡してやればOK。デフォルトだと読み込みプログレスバーが表示されます。

https://www.jspsych.org/overview/media-preloading/#manual-preloading



