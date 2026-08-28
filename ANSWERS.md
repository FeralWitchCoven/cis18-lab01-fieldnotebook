# Part B

1. In Sighting, make the fields private or protected and add getters. Then answer in ANSWERS.md: what did
   `private` buy you that Python's `_sightings` naming convention did not?

Java's access modifiers have given me defensive code where developers don't have to follow convention. The fields are truly private or protected.

2. FieldNotebook must compose its list, not inherit it. Then write two sentences on what would go wrong if
   FieldNotebook extends ArrayList<Sighting>. Be specific, name a method that would become available and
   should not be.

If FieldNotebook inherited instead of composing its list, we would have access to many different methods that we would not want. To be specific, it would add access to methods like remove or addAll, among others, diminishing the flexibility of the class instead of increasing its flexibility.

3. Add a describeAll() method to FieldNotebook that loops over List<Sighting> calling describe(). One call
   site, three different outputs. In ANSWERS.md, name the mechanism that makes that work and explain where
   the decision is made (compile time or run time?).

Adding the describeAll() method introduces delegation into the composition at compile time.

4. Add a second implementer of Describable that is not a Sighting — e.g. a WeatherNote. Add it to
   describeAll()'s handling without changing Sighting at all. This is the moment "program to an interface"
   stops being a slogan.

We should have programmed the Describable interface for all things in FieldNotebook. By not doing this, we have locked ourselves out of adding a WeatherNote as another Observable in FieldNotebook because it is coupled with Sighting.

# Part D

5. Where it is (class and method)

the class WeatherNote is not implemented in main()

6. What breaks when the program grows: be concrete, invent a plausible new requirement

To implement WeatherNote into the program, I'll need to go through and change multiple classes and methods to fit it. I will possibly require multiple new methods and classes to fit it into the program after the changes are implemented.

7. Your guess at how you would fix it, in plain English, no pattern names required

Going through with the changes that you made would've made it slightly easier in implementing WeatherNote.