**Use Case**
When you have a List of SObjects and want to have a new object yielded for every object inside.

**How to Use**

Take a list of Cases, and generate new cases for them based on the maximum value of the maintenance_cycle__c variable.

```java
    public class CreateRoutineMaintenanceRequest extends US.CollectInterfaceAbstract  {

        public override Object collectfn(List<SObject> lst, SObject value, Integer index){
			Case maintenance_object = (Case) value;

            Integer max_maintenance_cycles = Integer.ValueOf(maintenance_cycles[0]);
            Case new_maintenance_object = maintenance_object.clone();

	    new_maintenance_object.Status = 'New';
            new_maintenance_object.type='Routine Maintenance';
            new_maintenance_object.Date_Reported__c = Date.today();
            new_maintenance_object.Date_Due__c = Date.today().addDays(7);
            new_maintenance_object.Parent = maintenance_object;
            new_maintenance_object.ParentId = maintenance_object.Id;
            
            return new_maintenance_object;
        }
    }
```

**How does this work?**

    1. US cases_us = new US(trigger.new);
    2. cases_us.filter('Status', 'Closed');
    3. // List<Object> new_maintenance_objects = cases_us.collect(new CreateRoutineMaintenanceRequest());
    4. List<Case> new_maintenance_objects = (List<Case>) cases_us.collect(List<Case>.class, new CreateRoutineMaintenanceRequest());

1. You create a US Object.  It contains all the cases in a trigger (for this example).  
2. We filter out stuff we don't care about.  We only want to deal with items which are in a "Closed" state.
4.  We run the US.collect function.  It goes through each object in our post-filtered list, and passes it to the CreateRoutineMaintenanceRequest.collectfn method.  It then returns the result of each of these calculations in a list.

*Why did we comment out line 3 and go with line 4?*

While we may want to cast the return value to `List<Case>`, it is not actually possible to do so.  This is because the initial list in the Collect class was initialized as `List<Object>`.  To avoid having to go through each element of a list and casting everything to Case or SObject, we need to find a way to pass the Type to the class.

We have recently upgraded Collect to allow you to pass Types.  As such, you can pass the Type and US.Collect will initialize the return list as a `List<Case>`.  While it will return using the List<Object> Type, you can immediately cast it back as the list was initially constructed as a List<Case>.

**Why is this better?**

This is not necessarily the smallest version of the code.  I am pretty sure I could write something smaller.

However, this is easier to understand.

1. The trigger has everything at more-or-less the same level of abstraction.  An educated dev can read the whole thing and have an easy understanding of what is happening, and can dive down where necessary.

2. The code is decoupled.  You can test the CreateRoutineMaintenanceRequest class without referring to the trigger object.  You can reuse the class in other locations if necessary.  

3. This reduces the burden of entry.  Map / Reduce (which is Collect / Reduce in our case), Filter, and similar functions are normal parts of a developer's toolbox.  You use them in Haskel, Python, JavaScript, Java, and basically every other modern language.  Finding ways to re-use these concepts in Apex means developers from other languages get up to speed faster, while avoiding painful problems (100 queries, etc..)