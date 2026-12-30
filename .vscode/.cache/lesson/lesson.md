# Lesson: 7: Score Grader

Cheat concern: medium

## Estimated time

~40 minutes

## Goal

Write a C# method that turns a score into a letter grade, and test it with several scores.

## Concepts

if / else if / else with number ranges, why the order of the checks matters, a method with a number parameter, return values, and testing limits.

## Instructions (step by step)

Lesson: Score Grader. The student writes a C# method that turns a score into a letter grade, and test it with several scores.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Ranges. Recap if / else if / else from assignment 5. New idea: when the checks go in order, each else if already knows that the earlier checks were false, so a range often needs only one comparison. Show the shipping example. Checking both ends of a range with && is fine too.
3. The method. The student writes AssignGrade with one number parameter. It returns A for 90 or higher, B for 80 to 89, C for 70 to 79, and D for any other score. There is no F in this assignment.
4. Testing from Main. The student calls the method with at least four fixed scores, one for each letter, and prints each score with its grade.
5. Order and limits. Have the student try 90, 89, 80, 79, 70 and 69. Ask what a score of 95 would get if the check for C came first.
6. Explain it. Ask the student, in their own words, why the order of the checks matters.

Common mistakes: checking the lowest range first so high scores get a C, > where >= is needed so 90 becomes a B, separate ifs where else if is needed, gaps between ranges, adding an F that the assignment does not have.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Work out why the order of the checks matters by predicting what goes wrong when two of them are swapped. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Check the score ranges**
   Student must show: The code checks the ranges with if, else if and else, in an order that puts every score in exactly one group.
3. **Return the grade**
   Student must show: AssignGrade takes a number as its parameter and returns the letter as text for every score.
4. **Test four scores**
   Student must show: Main calls AssignGrade with at least four fixed scores that give all four letters, and shows each score with its grade.
5. **Test the limits**
   Student must show: The student ran scores right at the limits, such as 90 and 89, and the grades are right.
6. **Explain it**
   Student must show: The student explains in their own words why the order of the checks matters.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 35 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 25 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 20 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Each check knows the earlier ones were false

```csharp
int grams = 400;
if (grams > 1000)
    Console.WriteLine("Parcel");
else if (grams > 250)
    Console.WriteLine("Large letter");
else
    Console.WriteLine("Letter");
```

### A method that returns text

```csharp
static string RoomLabel(int number)
{
    return "Room " + number;
}
```

### Calling a method inside a line of output

```csharp
Console.WriteLine("Meet in " + RoomLabel(12));
Console.WriteLine("Lunch in " + RoomLabel(30));
```

### Testing around a limit

```csharp
int limit = 50;
Console.WriteLine(49 >= limit);
Console.WriteLine(50 >= limit);
Console.WriteLine(51 >= limit);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
