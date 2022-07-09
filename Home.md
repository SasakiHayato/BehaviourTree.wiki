<h1>BehaviorTreeの使用方法</h1>

<p>インストール</p>
<p>package => </p>

<hr>

<h2>BehaviorTreeの行動データの作成<h2>

<p>Create => TreeDataBase を選択</p>
<p>AI行動用のScriptableObjectが生成されます。</p>

***

<h2>BehaviorTreeの行動データの組み込み<h2>

<p>MasterConditionにデータがない場合デフォルトのAI行動になります。</p>
<p>--conditionTypeについて--</p>
<p>　　　Selecter => どれか一つでも条件がTrueを返した場合そのAI行動に移ります</p>
<p>　　　Sequence => 全ての条件がTrueを返した場合そのAI行動に移ります</p>

<p>--TreeTypeについて--</p>
<p>　　　Selecter => どれか一つの実行データを取得します。</p>
<p>　　　Sequence => 全ての実行データを順番に取得します。</p>

***

<h2>BehaviorTreeのExecuteデータの作成</h2>
<p>Create => BehaviorExecute から自作データの作成を行うことができます。</p>

<p>--Conditional--</p>
<p>　　　行動に移るための条件式を指定します</p>

<p>--Action--</p>
<p>　　　AI行動の指定します</p>

***

<h2>BehaviorTreeUserの設定</h2>

<p>BehaviorTreeUserコンポーネントを使用Objectにアタッチする</p>


