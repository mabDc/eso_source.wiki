  + JSONPath 
    - 形式 `@JSon:$.jsonPath` 或 `@JSon:jsonPath` 或 `$.jsonPath`
    - 标准规范 [goessner JSONPath - XPath for JSON](https://goessner.net/articles/JsonPath/)
    - 在线测试 [Jayway JsonPath Evaluator](http://jsonpath.herokuapp.com/)
    - 实现库 [dart-json-path](https://github.com/qhzhyt/dart-json-path.git)
    - 示例 [test](https://github.com/qhzhyt/dart-json-path/blob/master/test/test.dart)
    ```dart
    var jPathList = [
      "\$.store.book[*].author",
      "\$..book[*].author",
      "\$..author",
      "\$..store.book",
      ".book[1]",
      ".book[6]",
      ".book[-1].author",
      ".book[0, 1, 2].title",
      ".book[0 , 1, 2].title",
      ".book[-1:3].title",
      ".book[-1:3:].price",
      ".book[:3:].author",
      ".book[3::-1].author",
      ".book[::-1].author",
      ".book[::].author",
      ".book[-1::].title",
      ".book[::].price",
      ".book['price', 'title']",
      ".book[*]['price', 'title']",
      ".book[*]['price']",
      ".book[(1 + 1 * 1)]['price']",
      "\$..book[?(@.price <= \$['expensive'] && @.price >= 6)]",
      "\$..book[?(!(@.price <= \$['expensive'] && @.price >= 6))]",
      ".book[*][(@.attr)]",
      "\$..book[?(@.author =~ /.*REES/)]",
      "\$..book[?(@.author =~ /.*REES/i)]",
      ".book[?(@.attr == 'price')]",
      ".book[?(@.attr empty)]",
      ".book[?(@.attr isNull)]",
      "\$..book[*]",
      "\$..book[*].title.substr(0,5)",
      "\$..book[*].title.length(0,5)",
      "\$..book.title.length()",
      "\$..book[*].title.length().sum()",
      "\$..book.price.sum()",
      "\$..book[1:2]",
      ".book[01,2,34,5]",
      ".book[:-1]",
      ".book[1:12]",
      ".book[\$1:12]",
      ".book[:]",
      ".book[,]",
      ".book['a','b',  'c'].value[0].link",
      "\$..book[?(@.price <= \$['expensive'])]",
      "\$..book[?(@.author =~ /.*REES/i)]",
      ".book[*].length()",
      "\$.store.book[*].author.substr(0,9)",
      ".book[*].length().substr().aaaa...",
      ".book[0].length()",
      "\$..book[?(@.price <= \$['expensive'] && @.price >= 6)]",
      ".book[?(((@.price >= 16 || @.price <= \$['expensive'] && @.price >= 6)))]",
      ".book[((@.price || @.price <= \$['expensive']) && (@.price >= 6))]",
      ".book[((@.price || @.price <= \$['expensive']) && (@.price >= 3 + 6))]",
    ];
    ```
  
  + XPath
    - 形式 `@XPath:xpath` 或 `//xpath`
    - 标准规范 [W3C XPATH 1.0](https://www.w3.org/TR/1999/REC-xpath-19991116/) 
    - 实现库 [xpath_parse](https://pub.flutter-io.cn/packages/xpath_parse)
    - 说明 [xpath/README.md](https://github.com/codingfd/xpath/blob/master/README.md)
        ## Syntax supported:
        <table>
            <tr>
                <td width="250">Name</td>
                <td width="100">Expression</td>
            </tr>
            <tr>
                <td>immediate parent</td>
                <td>/</td>
            </tr>
            <tr>
                <td>parent</td>
                <td>//</td>
            </tr>
            <tr>
                <td>attribute</td>
                <td>[@key=value]</td>
            </tr>
            <tr>
                <td>nth child</td>
                <td>tag[n]</td>
            </tr>
            <tr>
                <td>attribute</td>
                <td>/@key</td>
            </tr>
            <tr>
                <td>wildcard in tagname</td>
                <td>/*</td>
            </tr>
            <tr>
                <td>function</td>
                <td>function()</td>
            </tr>
        </table>

        ### Extended syntax supported:

        These XPath syntax are extended only in Xsoup (for convenience in extracting HTML, refer to Jsoup CSS Selector):

        <table>
            <tr>
                <td width="250">Name</td>
                <td width="100">Expression</td>
                <td>Support</td>
            </tr>
            <tr>
                <td>attribute value not equals</td>
                <td>[@key!=value]</td>
                <td>yes</td>
            </tr>
            <tr>
                <td>attribute value start with</td>
                <td>[@key~=value]</td>
                <td>yes</td>
            </tr>
            <tr>
                <td>attribute value end with</td>
                <td>[@key$=value]</td>
                <td>yes</td>
            </tr>
            <tr>
                <td>attribute value contains</td>
                <td>[@key*=value]</td>
                <td>yes</td>
            </tr>
            <tr>
                <td>attribute value match regex</td>
                <td>[@key~=value]</td>
                <td>yes</td>
            </tr>
        </table>
        
        
    - 示例 [xpath_test](https://github.com/codingfd/xpath/blob/master/test/xpath_test.dart)
    ```dart
    import 'package:flutter_test/flutter_test.dart';
    import 'package:xpath_parse/xpath_selector.dart';

    final String html = '''
    <html>
    <div><a href='https://github.com'>github.com</a></div>
    <div class="head">head</div>
    <table><tr><td>1</td><td>2</td><td>3</td><td>4</td></tr></table>
    <div class="end">end</div>
    </html>
    ''';

    Future<void> main() async {
      test('adds one to input values', () async {
        var xpath = XPath.source(html);
        print(xpath.query("//div/a/text()").list());
        print(xpath.query("//div/a/@href").get());
        print(xpath.query("//div[@class]/text()").list());
        print(xpath.query("//div[@class='head']/text()").get());
        print(xpath.query("//div[@class^='he']/text()").get());
        print(xpath.query("//div[@class\$='nd']/text()").get());
        print(xpath.query("//div[@class*='ea']/text()").get());
        print(xpath.query("//table//td[1]/text()").get());
        print(xpath.query("//table//td[last()]/text()").get());
        print(xpath.query("//table//td[position()<3]/text()").list());
        print(xpath.query("//table//td[position()>2]/text()").list());
      });
    }
    ```


  + CSS
    - 形式 `@css:css` 或 `css`
    - 实现库 [csslib](https://pub.flutter-io.cn/packages/csslib)
    - 在线测试 [Try jsoup online: Java HTML parser and CSS debugger](https://try.jsoup.org/)

  + 正则
    - 形式 `##replaceRegex##replacement##replaceFirst`
    - 教程 [veedrin/horseshoe 2018-10 | Regex专题](https://github.com/veedrin/horseshoe#2018-10--regex%E4%B8%93%E9%A2%98)

      > [语法](https://github.com/veedrin/horseshoe/blob/master/regex/%E8%AF%AD%E6%B3%95.md)

      > [方法](https://github.com/veedrin/horseshoe/blob/master/regex/%E6%96%B9%E6%B3%95.md)

      > [引擎](https://github.com/veedrin/horseshoe/blob/master/regex/%E5%BC%95%E6%93%8E.md)
      
  + 自定义三种连接符：`&&, ||, %%`
  + 不支持动态内容，所有的规则解析以静态加载的内容为准。
  + 动态与静态的问题 [多多猫插件开发指南](https://www.kancloud.cn/magicdmer/ddcat_plugin_develop/1036896) 解释的很清楚
    > **2.5.2 插件的调试**<br>
    > ...<br>
    > **注意：** Ctrl+u和F12开发者工具Elements面板中显示源代码的的区别是前者显示的是不加载js的html源代码，后者显示的是加载内部外部js后的html代码。sited引擎读取前者代码，所以有时候在浏览器开发者工具（Console面板）能找出数据，在app里却报错，就是因为Ctrl+u源代码中没有相应数据。
  + 规则形式为 `rule##replaceRegex##replacement##replaceFirst`

###  JSONPath 与 XPath 语法参考 

- 来源是 [goessner JSONPath - XPath for JSON](https://goessner.net/articles/JsonPath/)

**数据文件**

```JSON
{ "store": {
    "book": [ 
      { "category": "reference",
        "author": "Nigel Rees",
        "title": "Sayings of the Century",
        "price": 8.95
      },
      { "category": "fiction",
        "author": "Evelyn Waugh",
        "title": "Sword of Honour",
        "price": 12.99
      },
      { "category": "fiction",
        "author": "Herman Melville",
        "title": "Moby Dick",
        "isbn": "0-553-21311-3",
        "price": 8.99
      },
      { "category": "fiction",
        "author": "J. R. R. Tolkien",
        "title": "The Lord of the Rings",
        "isbn": "0-395-19395-8",
        "price": 22.99
      }
    ],
    "bicycle": {
      "color": "red",
      "price": 19.95
    }
  }
}
```

**操作符**

XPath | JSONPath | Description
:--: | :--: | :---
`/` | `$` | the root object/element
`.` | `@` | the current object/element
`/` | `. or []` | child operator
`..` | `n/a` | parent operator
`//` | `..` | recursive descent. JSONPath borrows this syntax from E4X.
`*` | `*` | wildcard. All objects/elements regardless their names.
`@` | `n/a` | attribute access. JSON structures don't have attributes.
`[]` | `[]` | subscript operator. XPath uses it to iterate over element collections and for predicates. In Javascript and JSON it is the native array operator.
&#124; | `[,]` | Union operator in XPath results in a combination of node sets. JSONPath allows alternate names or array indices as a set.
`n/a` | `[start:end:step]` | array slice operator borrowed from ES4.
`[]` | `?()` | applies a filter (script) expression.
`n/a` | `()` | script expression, using the underlying script engine.
`()` | `n/a` | grouping in Xpath

**示例对比**

XPath | JSONPath | Result
:--: | :--: | :---
`/store/book/author` | `$.store.book[*].author` | the authors of all books in the store
`//author` | `$..author` | all authors
`/store/*` | `$.store.*` | all things in store, which are some books and a red bicycle.
`/store//price` | `$.store..price` | the price of everything in the store.
`//book[3]` | `$..book[2]` | the third book
`//book[last()]` | `$..book[(@.length-1)]`<br>`$..book[-1:]` | the last book in order.
`//book[position()<3]` | `$..book[0,1]`<br>`$..book[:2]` | the first two books
`//book[isbn]` | `$..book[?(@.isbn)]` | filter all books with isbn number
`//book[price<10]` | `$..book[?(@.price<10)]` | filter all books cheapier than 10
`//*` | `$..*` | all Elements in XML document. All members of JSON structure.
