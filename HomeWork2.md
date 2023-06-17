```
def calculate_distance(route, distances):
    total_distance = 0
    num_cities = len(route)
    for i in range(num_cities):
        city1 = route[i]
        city2 = route[(i + 1) % num_cities]  # Wrap around to the first city
        total_distance += distances[(city1, city2)]
    return total_distance

def tsp_2opt(cities, distances):
    # Initialize the initial route
    num_cities = len(cities)
    route = list(range(num_cities))

    # Flag to track if any improvement is made
    improvement = True

    while improvement:
        improvement = False

        for i in range(num_cities - 2):
            for j in range(i + 2, num_cities):

                # Calculate the distance of the current route
                current_distance = calculate_distance(route, distances)

                # Reverse the segment between cities[i] and cities[j]
                new_route = route[:i+1] + route[i+1:j+1][::-1] + route[j+1:]

                # Calculate the distance of the new route
                new_distance = calculate_distance(new_route, distances)

                # Check if the new route is an improvement
                if new_distance < current_distance:
                    route = new_route
                    improvement = True

    return route

# Define the distances between cities
distances = {
    (0, 1): 10,
    (1, 2): 15,
    (2, 3): 20,
    (3, 0): 25,
}

# Define the cities
cities = [0, 1, 2, 3]

# Solve the TSP using 2-opt
best_route = tsp_2opt(cities, distances)

print("Best Route:", best_route)
print("Best Distance:", calculate_distance(best_route, distances))
```
Ref: ChatGPT