
implants titanium (18k)
metal ceramic -- (6k) life time (8 to 10k) -- or zerchonium 

double 

cbct -- 

![2](https://user-images.githubusercontent.com/65204048/102006776-bc8a0180-3d49-11eb-9d03-ba7b7d8700b7.PNG)


```scala

package lectures.part2oop

/**
  * Created by Daniel.
  */
object Objects extends App {

  // SCALA DOES NOT HAVE CLASS-LEVEL FUNCTIONALITY ("static")
  object Person { // type + its only instance
    // "static"/"class" - level functionality
    val N_EYES = 2
    def canFly: Boolean = false

    // factory method
    def apply(mother: Person, father: Person): Person = new Person("Bobbie")
  }
  class Person(val name: String) {
    // instance-level functionality
  }
  // COMPANIONS

    println(Person.N_EYES)
    println(Person.canFly)

    // Scala object = SINGLETON INSTANCE
    val mary = new Person("Mary")
    val john = new Person("John")
    println(mary == john) //returns false as those are class initialted 

    val person1 = Person
    val person2 = Person
    println(person1 == person2) //returns true

    val bobbie = Person(mary, john) //== val bobbie = Person.apply(mary,john)
  
// Scala Applications = Scala object with
  // def main(args: Array[String]): Unit  // we can use this def or extends App to execute in intellij


  val k = 6.67e-11

}```


