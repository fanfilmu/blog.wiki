Dodaj do aplikacji funkcjonalność dodawania artykułów sponsorowanych.

Artykuł sponsorowany:
1. Zachowuje się jak zwykły artykuł (dosłownie *jest nim*, skorzystaj z dziedziczenia: `class SponsoredArticle < Article`) - [STI](http://api.rubyonrails.org/classes/ActiveRecord/Inheritance.html)
2. Ma dodatkową relację `:company`, informującą o tym, która firma zasponsorowała ten artykuł. Nie dodawaj klucza obcego `company_id` do tabeli `articles` - ponieważ zwykłe artykuły nie mają takiej relacji