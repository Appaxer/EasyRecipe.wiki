As discussed previously, the application only contains a single activity, and all different screens are fragments. To simplify the navigation between them, it has been used the **Navigation Component**. This library simplifies navigation between fragment or activities in the application by automatically generating all the needed code to replace the fragments according to an XML file called the **navigation graph**. In this section, we will describe how it is used in the project. Before starting, however, if you do not know the fundamentals of this library, we recommend you to have a look at [Navigation Component documentation](https://developer.android.com/guide/navigation/navigation-getting-started)

## Navigation graphs

In the application, there are two navigation graphs:
- `nav_graph`: It contains the interaction with top-level fragments, being `MainFragment` the only one in this case.
- `main_fragment_nav_graph`: It contains the interactions with the fragments displayed in the `BottomNavigationView`.

Since the `BottomNavigationView` and the `ToolBar` are synchronized with the `main_fragment_nav_graph`, we are indeed navigating when we click on an icon with the navigation component. The top-level fragments in the graph are displayed in the bottom bar, and when navigating to other fragments, a *back* arrow is displayed in the `ToolBar`.

## Navigating between fragments

Instead of using the default methods for navigating between fragments in `BaseFragment`, we have defined the `navigate()` and `navigateUp()` method. On the one hand, the `navigate()` method navigates between two fragments given a `navDirections`.

```kotlin
val action = RecipesFragmentDirections
    .actionRecipesFragmentToRecipeDetail(state.recipe.name, state.recipe)
navigate(action)
```

On the other hand, the `navigateUp()` method navigates to the previous fragment in the back stack.

There are two differences between those methods and the approaches detailed in Navigation Component:
- `NavController`: since there are two nav graphs, we need to specify which one we are shown the destination fragment. The `navigate()` method accepts as a parameter the `NavController` we have to use when navigating, being the `findNavController()` the default one. When navigating to the fragments from the `BottomNavigationView`, we should use the `NavController` from the inner `NavHostFragment`.
- `BaseViewModel`: when navigating to another fragment, since the system might store it in the back stack, we need to remove the current state of the `BaseViewModel` by setting it to `ScreenState.Nothing`.

## Adding a bottom navigation
When adding a fragment to the `BottomNavigationView`, we have to add `main_fragment_nav_graph.xml` as a top-level destination. Then we need to add it into `bottom_navigation_menu.xml`, with a label and an icon. **The id of the menu item has to be the same as the fragment it refers to.**

Then we have to add it into the `AppBarConfiguration`, located in `MainFragment`.
```kotlin
val appBarConfiguration = AppBarConfiguration(
    topLevelDestinationIds = setOf(
        R.id.recipesFragment,
        R.id.searchFragment,
        R.id.favoriteFragment,
        R.id.settingsFragment
    )
)
```

If you want to add a custom name to the top bar, then you have to pass it as an argument to the fragment and refer it into the `main_fragment_nav_graph.xml`.
```xml
<fragment
    android:id="@+id/recipeDetail"
    android:name="org.easyrecipe.features.recipedetail.RecipeDetailFragment"
    android:label="{recipeName}"
    tools:layout="@layout/fragment_recipe_detail">
    <argument
        android:name="recipeName"
        app:argType="string" />
    <argument
        android:name="recipe"
        app:argType="org.easyrecipe.model.Recipe" />
    <action
        android:id="@+id/action_recipeDetail_to_createRecipeFragment"
        app:destination="@id/createRecipeFragment" />
</fragment>
```
