Hi there!

The fact that you're here implies that you're looking for the search API documentation used within the ReserchKernel project.

Let's begin!

So, we basically have two APIs right now.

#### 1. Search papers by category:

This API provides the support to list papers by `start_date`, `end_date`, `category` and `primary_category`.

```
GET /papers/search
```
Examples:
```
1. GET http://localhost:8000/papers/search?start_date=01/01/2016
```
```
2. GET http://localhost:8000/papers/search?start_date=01/01/2016&end_date=01/01/2018
```
```
3. GET http://localhost:8000/papers/search?start_date=01/01/2016
{
	"category": "math"
}
```
```
4. GET http://localhost:8000/papers/search?start_date=01/01/2016
{
	"category": "math",
        "primary_category": "xyz"
}
```

#### 2. Fetch recent papers

This API returns the most recently published papers.

```
GET /papers/recent
```