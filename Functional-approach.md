### Map (Select) & FlatMap (SelectMany)

```csharp

public class PhoneNumber
{
    public string Number { get; set; }
}

public class Person
{
    public IEnumerable<PhoneNumber> PhoneNumbers { get; set; }
    public string Name { get; set; }
}

IEnumerable<Person> people = new List<Person>();

// Select gets a list of lists of phone numbers
IEnumerable<IEnumerable<PhoneNumber>> phoneLists = people.Select(p => p.PhoneNumbers);

// SelectMany flattens it to just a list of phone numbers.
IEnumerable<PhoneNumber> phoneNumbers = people.SelectMany(p => p.PhoneNumbers);

// And to include data from the parent in the result: 
// pass an expression to the second parameter (resultSelector) in the overload:
var directory = people
   .SelectMany(p => p.PhoneNumbers,
               (parent, child) => new { parent.Name, child.Number });

```

Reference at https://stackoverflow.com/questions/958949/difference-between-select-and-selectmany

### Push vs Pull model

![](https://www.codeproject.com/KB/cs/646361/WhatHowWhere.jpg)

### Subject Types in Reactive Programming

- Subject: get every event that this Subject emits after you have subscribed (including complete)
![](https://cdn-images-1.medium.com/max/1000/1*q-dcW2ShfaUKxxuzPhS_sQ.png)
- BehaviorSubject: receives the last event that occurred before the subscription
![](https://cdn-images-1.medium.com/max/1000/1*32LER_zQU3nXEsnbQkC-sQ.png)
- ReplaySubject: receives all past events when it subscribes
![](https://cdn-images-1.medium.com/max/1000/1*cxZnd-MUMMkqQyxOMr6M6g.png)
- AsyncSubject: wait for complete to emit the last event and then the complete event
![](https://cdn-images-1.medium.com/max/1000/1*atJu-haBIebV1dQImnnb_g.png)

Check out [https://medium.com/front-end-hacking/creating-an-observable-with-angular-part-ii-the-4-different-types-3d8fd2835850](https://medium.com/front-end-hacking/creating-an-observable-with-angular-part-ii-the-4-different-types-3d8fd2835850).

### Use-cases to use Reactive Extension methods

Check out at https://github.com/kaushikgopal/RxJava-Android-Samples#14-pagination-with-rx-using-subjects