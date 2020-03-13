### 1. 增加tags.html文件到header.html文件所在的目录。tags.html文件的内容为:  
```
<h3 class="sitetaglisttitle">Tags</h3>
<ul class="sitetaglist">
    {{ range first 100 .Site.Taxonomies.tags.ByCount }}
        {{ if ge .Count 1 }}
            <li><a href="/tags/{{ .Name | urlize }}">{{ .Name }} ({{ .Count }})</a></li>
        {{ end }}
    {{ end }}
</ul>
```  
### 2. 并修改header.html：
```
<header id="header">
           <!--
            <a id="logo" href="{{ .Site.BaseURL }}"><img src="https://www.gravatar.com/avatar/1a2807faf3cca1667ff6f04bf5886eff.png" alt="{{ .Site.Title }}" /></a>
            -->
            <h1><a href="{{.Site.BaseURL}}">{{.Site.Title}}</a></h1>
            <p>{{.Description}}</p>

            {{ partial "follow.html" . }}
            {{ partial "navigation.html" . }}
            {{ partial "tags.html" . }}  <!--增加tags-->
</header>
```  
### 3. 编写的博客md文件要加个tag标记  
```
+++
date = "2016-05-29T23:56:41+08:00"
draft = true  #注意在发布到github page时,要为false非草稿,否则文章无法发布
title = "test"
tags = "test" #增加tag标记
+++
```  
>参考文献：https://blog.csdn.net/justheretobe/article/details/51615554?depth_1-utm_source=distribute.pc_relevant.none-task&utm_source=distribute.pc_relevant.none-task  
