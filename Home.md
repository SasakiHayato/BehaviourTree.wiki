<h1>BehaviorTreeの使用方法</h1>

<p>試作段階です。</p>

<p>インストール</p>
<p>package => 
<a href = "https://github.com/SasakiHayato/BehaviorTreeNode/releases/tag/test">Behavior Tree</a> 
</p>

<hr>

<h2>BehaviorTreeの行動データの作成<h2>

<p>Create => Tree Data Base を選択</p>
<p>AI行動用のScriptableObjectが生成されます。</p>

***

<h2>BehaviorTreeの行動データの組み込み<h2>

<p>MasterConditionにデータがない場合デフォルトのAI行動になります。</p>
<p>--conditionTypeについて--</p>
<p>　　　Selector => どれか一つでも条件がTrueを返した場合そのAI行動に移ります</p>
<p>　　　Sequence => 全ての条件がTrueを返した場合そのAI行動に移ります</p>

<p>--TreeTypeについて--</p>
<p>　　　Selector => どれか一つの実行データを取得します。</p>
<p>　　　Sequence => 全ての実行データを順番に取得します。</p>

***

<h2>BehaviorTreeのExecuteデータの作成</h2>
<p>Create => Behavior Execute から自作データの作成を行うことができます。</p>

<p>--Conditional--</p>
<p>　　　行動に移るための条件式を指定します</p>
<p>　　　Setup() => ゲーム開始時に一度だけ呼ばれます。(Start関数)</p>
<p>　　　Try() => 作成した条件の成否を返します</p>
<p>　　　Initialize() => 初期化する値を設定します。</p>

<p>--Action--</p>
<p>　　　AI行動の指定します</p>
<p>　　　Setup() => ゲーム開始時に一度だけ呼ばれます。(Start関数)</p>
<p>　　　Execute() => 作成した行動を行います。行動が終了時Trueを返すようにします。</p>
<p>　　　Initialize() => 初期化する値を設定します。</p>

***

<h2>BehaviorTreeUserの設定</h2>

<p>BehaviorTreeUserコンポーネントを使用Objectにアタッチする</p>
<p>Run Update の指定。　チェックをしている場合Updateで呼ばれます。</p>
<p>　　　=> チェックをしていない場合BehaviorTreeUserコンポーネントのOnNextから呼ぶことができます。</p>
<p>Offsetの指定。NullであればアタッチされたゲームオブジェクトのTransformを指定します。</p>
<p>Limit Conditional Count の指定。 特殊行動がある際に何個あるのかの最大数を指定します。</p>
<p>Tree Data List の指定。 作成したTreeDataBaseをアサインします。</p>
<p>　　　=> Listの上から順にデータをしらべますが、 MasterConditionにデータが入っていない場合そのデータは調べる順番を後ろに回します。</p>

***

<h2>デフォルトであるExecuteデータについて</h2>

<p>--Condition--</p>
<p>　　　Condition Console => デバッグ用のConsole出力を行います。</p>
<p>　　　Condition limit => 特殊行動のための条件です。</p>
<p>　　　Condition Test Access => デバッグ用の条件です。指定した成否を返します。</p>

<p>--Action--</p>
<p>　　　Action Console => デバッグ用のConsole出力を行います。</p>
<p>　　　Action Is Call Condition Limit => 特殊行動が行われたことの通知。特殊行動が行われる際に、Executeの先頭に呼ばれるようにしてください。</p>
<p>　　　Action Wait => 指定した時間何もしないAI行動です。</p>


