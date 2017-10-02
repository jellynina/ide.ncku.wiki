請先閱讀Codepen自定義html css模組使用[說明](_自定義模組說明.md)。

Codepen: [link](https://codepen.io/jellynina/pen/KvqJrJ)

![系網頁header menu](http://bg004.web.ncku.edu.tw/ezfiles/417/1417/img/3186/wiki-idHeader.png)

```html
<div class="ikea_header">
  <div class="logo">
    <a href="/bin/home.php"><img src="http://bg004.web.ncku.edu.tw/ezfiles/417/1417/img/3131/Head_title.png" alt="成功大學工業設計系" class="logo-img"></a>
  </div>

  <div class="menu">
    <nav class="menu-nav">
      <a id="menuToggle" class="menu-btn">
        <span class="menu__item--1"></span>
        <span class="menu__item--2"></span>
        <span class="menu__item--3"></span>
      </a>
    </nav>
    <ul class="menu-list">
      <li><a href="/bin/home.php ">首頁</a></li>
      <li><a href="/files/11-1417-83-preview.php?Lang=zh-tw">最新消息</a></li>
      <!--<li><a href="">系所簡介</a></li> -->
      <li><a href="/files/90-1417-1.php?Lang=zh-tw">系上成員</a></li>
      <li><a href="/files/90-1417-2.php?Lang=zh-tw">系上課程</a></li>
      <li><a href="/files/90-1417-3.php?Lang=zh-tw">學生實習工廠</a></li>
      <li><a href="http://www.ide.ncku.edu.tw/sposad/" target="_blank">菁培網站</a></li>
    </ul>
  </div>

</div>
```

## 新增Menu項目
若需要新增Menu連結，在`<ul class="menu-list">`後面插入`<li>`項目即可

```html
<li><a href="連結URL">項目顯示名稱</a></li>
```

若是屬於外部連結（如：經培網站），則務必加上`target="_blank"`。
