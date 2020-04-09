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
