When developing Android apps, we need to define an architecture that defines the way classes are organised and their interactions. We have used the [Clean Architecture with Model-View-ViewModel (MVVM)](https://www.toptal.com/android/android-apps-mvvm-with-clean-architecture)

## Clean architecture
In this architecture, the application is organized in layers, with the constraint that each one can only know the inner layers.

![](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

Source: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html

The entities, also known as models, are the most inner layer; thus, the others might have instances of the models. In large Android applications, the layers might be separated by modules. However, since the project is relatively small, we have decided to use just packages instead.

Suppose we have 3 classes named `A`, `B`, and `C`, which belong to the *Controllers*, *Use Cases* and *Entities* layers. The following relations are possible:
- A -> B
- A -> C
- B -> C

The arrow indicates that the first-class might have an instance of the second one as a property. However, the following relations are impossible:
- C -> B
- C -> A
- B -> A

To communicate with an outer layer, we have to use an interface, which has to be injected into the constructor. In the project, we will always use constructor injection, except for fragments. (See [Dependency Injection](https://github.com/EasyRecipe/Easy-Recipe/wiki/Dependency-injection) for more information)

## Execution flow

In the project, we are going to use a 5 layer architecture:
- Fragment: displays the components and respond to user interactions
- ViewModel: controls the fragment logic
- Use cases: performs an action in the application
- Repository: hides the interaction to local databases and APIs to the use case, following the [Repository Pattern](https://medium.com/swlh/repository-pattern-in-android-c31d0268118c)
- DataSource: it can be either the `LocalDataSource` or the `RemoteDataSource`, which will interact with local databases and remote APIs respectively using the [DAO pattern](https://en.wikipedia.org/wiki/Data_access_object)

![](https://uploads.toptal.io/blog/image/127608/toptal-blog-image-1543413671794-80993a19fea97477524763c908b50a7a.png)

Source: https://www.toptal.com/android/android-apps-mvvm-with-clean-architecture