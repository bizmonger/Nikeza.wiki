<h2>Intro</h2>
In this post, I will attempt to document my understanding of how to do Dependency Injection within Elm.

Dependency Injection is a technique used to provide a set of dependencies that a system requires at runtime. This technique is especially advantageous when testing that the system complies with business rules without having to provide all of the dependencies that a production environment may require.

Here's a [video in which I discuss the implementation details.](https://www.youtube.com/watch?v=i8oElxSDj0U&w=560&h=315)
<h2>Function Interface</h2>
To support Dependency Injection within a functional programming paradigm, we can create a type to represent the interface to a function. To accomplish this, we need to specify the signature of the arbitrary function.

<br/>

<strong>
<br/>

Here's a type called <em>LoginFunction</em> within the <em>Domain.Core</em> module along with its signature:</strong>
<br/>

    type alias Loginfunction =
        Login.Model -> Login.Model

We can then use this type as an interface to a function. Hence, we can pass a function as an argument to the <em>tryLogin</em> function as well as other parameters.

<br/>
<strong>Here's an example:</strong>
<br/>
<br/>

    tryLogin : Login.Loginfunction -> String -> String -> Login.Model
    tryLogin loginf username password =
        loginf <| Login.Model username password False

<h2>Test API</h2>

The TestAPI is a server library that is designed to support testing by executing client requests. These requests can be for serving up some arbitrary value to the client or by executing some arbitrary operation that adheres to an interface that the client is required to comply with.

<strong>Here's the implementation of the <em>TestAPI's tryLogin</em> function:</strong>
<br/>

    module Tests.TestAPI exposing (..)
    
    import Controls.Login as Login exposing (Model)
    
    tryLogin : Login.Model -> Login.Model
    tryLogin credentials =
        let
            successful =
                String.toLower credentials.username == "test" && String.toLower credentials.password == "test"
        in
            if successful then
                { username = credentials.username, password = credentials.password, loggedIn = True }
            else
                { username = credentials.username, password = credentials.password, loggedIn = False }

<h2>Registering Dependencies</h2>

We can engineer our webpage to have the capability to run in either isolation or integration mode. Isolation mode means that our webpage will not rely on system integration (i.e. web server) to function. Hence, our webpage is its own self-contained system. Integration mode, on the other hand, means that our system does require external systems in order for the webpage to be functional.

<br/>
<strong>Here's some of the code to do it:</strong>
<br/>
<br/>

    import Domain.Core exposing (..)
    import Controls.Login as Login exposing (..)
    import Tests.TestAPI as TestAPI exposing (tryLogin)
    import Services.Server as Services exposing (tryLogin)
    ...
    -- CONFIGURATION
    
    configuration : Configuration
    configuration =
        Isolation -- SET CONFIGURATION HERE ! ! !
    
    type Configuration
        = Integration
        | Isolation
    
    type alias Dependencies =
        { tryLogin : Login.Loginfunction }
    
    runtime : Dependencies
    runtime =
        case configuration of
            Integration ->
                Dependencies Services.tryLogin
    
            Isolation ->
                Dependencies TestAPI.tryLogin

<br/>
<strong>The client code was updated with the following call to the tryLogin function:</strong>
<br/>
<br/>

    OnLogin subMsg ->
        case subMsg of
            Login.Attempt v ->
                let
                    latest =
                        Login.update subMsg model.login
                in
                    { model | login = runtime.tryLogin latest }

<h2>Conclusion</h2>
In conclusion, I attempted to document my journey of learning Elm by exploring Dependency Injection.