A complete sample can be found in the repository in the samples project.

### Filter & Map
    @Override
    public IQueryable<Apple> getApples() {
        return this.fruits.filter(f -> f instanceof Apple).map(f -> (Apple)f);
    }
