Dodaj do aplikacji funkcjonalność dodawania artykułów sponsorowanych.

Artykuł sponsorowany:
1. Zachowuje się jak zwykły artykuł (dosłownie *jest nim*, skorzystaj z dziedziczenia: `class SponsoredArticle < Article`) - [STI](http://api.rubyonrails.org/classes/ActiveRecord/Inheritance.html)
2. Ma dodatkową relację `:company`, informującą o tym, która firma zasponsorowała ten artykuł. Nie dodawaj klucza obcego `company_id` do tabeli `articles` - ponieważ zwykłe artykuły nie mają takiej relacji

Co powinno działać w konsoli:

```ruby
Company.create!(name: "Test company")

SponsoredArticle.create!(company: Company.last, title: "The Most Awesome Thing", author: User.first)
Article.create!(type: "SponsoredArticle", company: Company.last, title: "The Next Most Awesome Thing", author: User.first)

Promotion.count #=> 2
Article.last.company.name #=> "Test company"
```