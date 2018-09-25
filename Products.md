To add a product [[domain object|Domain-objects]] to the project, create it:

    PRODUCT = Product(name="Foo bar", short_name="FB")

And add it to the project:

    PROJECT.add_process(PRODUCT)

As the product domain object doesn't have any [[requirements|Requirements]] by default, you need to add them:

    PRODUCT = Product(
        name="My product", short_name="MP",
        added_requirements=[requirement.CodeQuality, requirement.UnitTests])

Instead of the general product domain object, you can also use one of the product subclasses: `Application` and `Component`. 

Products (and thus Applications and Components) take one configuration argument: `is_main`. This Boolean flag tells HQ whether to count the size of the product towards the total size of the project. Its default value is true. Set it to false to e.g. exclude test components from the total size:

    TEST_COMPONENT = Component(
        name="Test component", short_name="TC", is_main=False)
