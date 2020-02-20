タイトルの設定は`navigationViewController`を使う。  
上のメニューバーから`Editor`→`embed in`→`navigation view controller`を選択。  
Storyboard上のタイトルのところをタップして、inspector areaの`title`に入力。

ViewControllerに対応するclassの作り方
Storyboardの3つあるうちの左のボタンをクリックした状態で、プロジェクト名のフォルダを右クリックし`New File`→`Cocoa Touch Class`で作成。
Storyboardの3つあるうちの左のボタンをクリックした状態で、inspector areaのclassを設定。

### 画面遷移
Storyboard上で＋をタップし、UIViewControllerを選択しStoryboardに追加する。  
Storyboardの3つあるうちの左のボタンをクリックした状態で、プロジェクト名のフォルダを右クリックし`New File`→`Cocoa Touch Class`で作成。  
Storyboardの3つあるうちの左のボタンをクリックした状態で、inspector areaの`Custom Class`からclassを設定。  
遷移前の画面のStoryboardの3つあるうちの左のボタンを右クリックしながら遷移後の画面まで伸ばし、`manual segue`→`show`
Storyboard上のSegueを選択した状態で、inspector areaの`StoryboardSegue`→`identifier`に好きな文字列を入力。

### UITableViewController
TableViewCellのidentifierに、tableViewメソッドの`withIdentifier:`の後の文字列をコピペ。

セルのstyleの変更  
StoryboardのScene階層の`Table View Cell`を選択。
Inspector areaからStyleを選択し、以下の4つを選べる。
- Basic
- Right detail
- Left detail
- Subtitle

アプリ起動時に最初に呼ばれるViewController  
`insp5`の`Is Initial View Controller`にチェック。

配列の要素の個数  
`配列名.count`で取得。

UILabelの表示文字列を変更  
`UILabel.text = "hoge"`

