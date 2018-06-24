Dodaj możliwość flagowania (jako "podejrzane") obiektów - artykułów i komentarzy.

Etap 1.
1. Dodaj model `Flag` z relacją polimorficzną `flaggable`, informującą jaki rekord jest oflagowany. [Relacje polimorficzne](http://guides.rubyonrails.org/association_basics.html#polymorphic-associations)
2. Stwórz moduł `Flaggable` w `models/concerns`, który doda następujące metody instancyjne do klas, do których zostanie zaincludowany:

* `#flag!` - tworzy nowy rekord `Flag` powiązany z danym rekordem
* `#unflag!` - usuwa flagę powiązaną z danym rekordem
* `#flagged?` - zwraca `true` jeżeli rekord jest oflagowany, `false` w przeciwnym przypadku

3. Dodaj moduł `Flaggable` do artykułów i komentarzy.

```ruby
article = Article.last
comment = Comment.last

comment.flagged? #=> false
comment.flag!
comment.flagged? #=> true
comment.unflag!
comment.flagged? #=> false

article.flag!
article.flag! #=> jakiś błąd :)
article.flagged? #=> true
```