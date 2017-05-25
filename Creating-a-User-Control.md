<h2>Intro</h2>
This post attempts to document my journey of building a user-control in Elm. The user-control that I'm building is a login control.

Here's a [video on this post](https://www.youtube.com/embed/37bmsS-HNS4).

<br />

<h2>Building the Login Control</h2>
The following is the code for the <em>Login</em> control:

    module Domain.Login exposing (..)
    
    import Html exposing (..)
    import Html.Attributes exposing (..)
    import Html.Events exposing (..)
    
    -- MODEL
    
    type alias Model =
        { username : String
        , password : String
        , loggedIn : Bool
        }
    
    model : Model
    model =
        Model "" "" False
    
    -- UPDATE
    
    type Msg
        = UserInput String
        | PasswordInput String
        | Attempt ( String, String )
    
    update : Msg -> Model -> Model
    update msg model =
        case msg of
            UserInput v ->
                { model | username = v }
    
            PasswordInput v ->
                { model | password = v }
    
            Attempt ( username, password ) ->
                if String.toLower username == "test" && String.toLower password == "test" then
                    { model | loggedIn = True }
                else
                    { model | loggedIn = False }
    
    -- VIEW
    
    view : Model -> Html Msg
    view model =
        div []
            [ input [ class "signin", type_ "submit", value "Signin", onClick <| Attempt ( model.username, model.password ) ] []         , input [ class "signin", type_ "password", placeholder "password", onInput PasswordInput, value model.password ] []         , input [ class "signin", type_ "text", placeholder "username", onInput UserInput, value model.username ] []         ]

Note that we have the following messages within the code above:

    type Msg     = UserInput String     | PasswordInput String     | Attempt ( String, String )

The messages (i.e. union cases) above that have their own attached data are used to update the state of our <em>Login</em> model. Therefore, we can examine the code below to understand observe how the messages get sent:

    [code language="CSharp"] view : Model -> Html Msg
    view model =
        div []
            [ input [ class "signin", type_ "submit", value "Signin", onClick <| Attempt ( model.username, model.password ) ] []
            , input [ class "signin", type_ "password", placeholder "password", onInput PasswordInput, value model.password ] []
            , input [ class "signin", type_ "text", placeholder "username", onInput UserInput, value model.username ] []
            ]

Note that the code for the <em>Login</em> control follows the standard structure of Elm's (<em>Model, View, Update</em>) architecture. Hence, there's no new paradigm being introduced for that code. However, there is a little bit of ceremony within the parent control that will embed the login control.
<h2>Embedding the User Control</h2>
The following code reflects the <em>parent</em> control of the <em>Login</em> control:

    module Home exposing (..)
    
    import Domain.Core exposing (..)
    import Domain.Login as Login exposing (..)
    import Html exposing (..)
    import Html.Attributes exposing (..)
    
    main =
        Html.beginnerProgram
            { model = model
            , update = update
            , view = view
            }
    
    -- MODEL
    
    type alias Model =
        { videos : List Video
        , articles : List Article
        , login : Login.Model
        }
    
    model : Model
    model =
        { videos = [], articles = [], login = Login.model }
    
    init : ( Model, Cmd Msg )
    init =
        ( model, Cmd.none )
    
    -- UPDATE
    
    type Msg
        = Video Video
        | Article Article
        | Submitter Submitter
        | Search String
        | Register
        | Login Login.Msg
    
    update : Msg -> Model -> Model
    update msg model =
        case msg of
            Video v ->
                model
    
            Article v ->
                model
    
            Submitter v ->
                model
    
            Search v ->
                model
    
            Register ->
                model
    
            Login subMsg ->
                let
                    newState =
                        Login.update subMsg model.login
                in
                    { model | login = newState }
    
    -- VIEW
    
    view : Model -> Html Msg
    view model =
        div []
            [ header []
                [ label [] [ text "Nikeza" ]
                , model |> sessionUI
                ]
            , footer [ class "copyright" ]
                [ label [] [ text "(c)2017" ]
                , a [href ] [ text "GitHub" ]
                ]
            ]
    
    sessionUI : Model -> Html Msg
    sessionUI model =
        let
            loggedIn =
                model.login.loggedIn
    
            welcome =
                p [] [ text <| "Welcome " ++ model.login.username ++ "!" ]
    
            signout =
                a [ href "" ] [ label [] [ text "Signout" ] ]
        in
            if (not loggedIn) then
                Html.map Login <| Login.view model.login
            else
                div [ class "signin" ] [ welcome, signout ]

Let's first break down the plumbing required for the <em>parent</em> control to use the embedded <em>Login</em> control.

<h3>Model</h3>
We add a property (i.e. <em>login</em>) to our Model record that is of type <em>Login.Model</em> which is defined within our embedded <em>Login</em> user-control.

<b>Here's the code:</b>

    type alias Model =
        { videos : List Video
        , articles : List Article
        , login : Login.Model
        }

<h3>Message</h3>
Our <em>parent</em> control needs to define a message case that correlates to the message type that's defined within the embedded <em>Login</em> control.

<b>Here's the code:</b>

    type Msg
        = ...
        | Login Login.Msg

So in the discriminated union above (i.e. <em>Msg</em>), we declared a message case value named "<em>Login</em>" and associate an argument of type <em>Msg</em> that references the embedded <em>Login</em> control's <em>Msg</em> type.
<h3>Update</h3>
Once our message case value is declared (which references the <em>Msg</em> type of the <em>Login</em> control), we then write code for our <em>Update</em> function on our <em>parent</em> control.

<b>Here's the code:</b>

    update : Msg -> Model -> Model
    update msg model =
        case msg of
            ...
            Login subMsg ->
                let
                    newState =
                        Login.update subMsg model.login
                in
                    { model | login = newState }

The code above takes the value of our "<em>Login</em>" case value and applies it to the <em>Update</em> function of the <em>Login</em> module along with the required <em>model</em> argument.
<h2>Conclusion</h2>
In conclusion, I attempted to document my journey of building a user control in Elm.
