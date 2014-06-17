What is Outcome.NET?
==============

Outcome.NET is a fluent wrapper for .NET that eliminates plumbing code around failure-prone functions.

Ever write a method that could fail unexpectedly, like a call out to a web service you don't fully trust?

It would be great to just return the expected result, but usually you end up either using exceptions or writing wrappers, essentially plumbing, to handle cases where the resource is unavailable or does something erratic. 

Outcome.NET replaces that plumbing code with simple, expressive calls that just work.

How do I use Outcome.NET?
==============
Here's the classic scenario: you're calling a resource that works 99% of the time, but it's out on the internet somewhere, and could fail. You need wrap all your results in an object with metadata like: 

- Did the request succeed?
- If it failed, why? 
- The actual result, if we have one.

So lets say, specifically, that we want to call a web service and then, if we get a valid response, do some important things with it. If it's a bad response, we probably want to log it and handle that gracefully. In this example we will just write failures to the console and return. 

**Our code might look like this:**

```
public void ProcessRequest()
{
    IOutcome<ResultExample> ResultOutcome = ExecuteCallToWebService();

    if (!ResultOutcome.Success)
    {
        Console.Write(ResultOutcome.Messages[0]);  //Calling .ToString() is better, it concats all messages. 
        return;
    }

    DoImportantThingsWithResult(ResultOutcome.Value);
}
```
As you can see, **IOutcome<ResultExample>** is a generic wrapper that contains the result and some very basic metadata. The metadata includes:

- **.Success:** a Boolean indicating whether the request succeeded.
- **.Messages[]:** a List<string> that usually contains failure messages.  
- **.Value:** Not metadata strictly speaking, this is the data itself. It's of T, in this case ResultExample. 

That's it. The API is extremely simple. 

So how do we go about building these outcomes up inside the request? 

**Here's the code for ExecuteCallToWebService(), where the IOutcome<ResultExample> is generated:**

```
public IOutcome<ResultExample> ExecuteCallToWebService()
{
    ResultExample Result;
            
    try
    {
        Result = RiskyCall();
    }
    catch (Exception Ex)
    {
        return Outcomes.Failure<ResultExample>().FromException(Ex); //Adds Ex.Message to the message list
    }

    return Outcomes.Success<ResultExample>().WithValue(Result)
                                            .WithMessage("It worked!");
}
```
