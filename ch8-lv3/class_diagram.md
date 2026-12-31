```mermaid
classDiagram
    class Product {
        -String productId
        -String productName
        -String category
        +Product(String productId, String productName, String category)
        +getProductId() String
        +getProductName() String
        +getCategory() String
    }

    class Review {
        -String productId
        -String reviewer
        -int rating
        -String comment
        +Review(String productId, String reviewer, int rating, String comment)
        +getProductId() String
        +getReviewer() String
        +getRating() int
        +getComment() String
    }

    class ProductRepository {
        -Product[] products
        -int count
        +ProductRepository(int capacity)
        +save(Product product) void
        +findById(String productId) Product
    }

    class ReviewService {
        -ProductRepository productRepository
        -Review[] reviews
        -int reviewCount
        +ReviewService(ProductRepository productRepository, int reviewCapacity)
        +addReview(Review review) void
        +printAllReviews() void
        +calcAverageRating(String productId) double
    }

    ProductRepository "1" o-- "0..*" Product : contains
    ReviewService "1" o-- "0..*" Review : manages
    ReviewService "1" --> "1" ProductRepository : uses
    Review "0..*" ..> "1" Product : references
```