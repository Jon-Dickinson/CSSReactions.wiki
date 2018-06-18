# CSS Reactions

A postmodern front-end web development approach that is based on an extrapolation of the W3C Visual Formatting Model and expressed in component orientated and function orientated naming conventions.


## Postmodern Front-end Web Development

Front-end web developers should focus on engineering unique variations of compatible, reusable and useful HTML structures and spend less energy confusing the ideologies of data management techniques with the fundamental principles and rules of the language being managed. Authoring coherent, consistent and organised code is important. It is important to those who share a similar perception of it.

CSS already exists.


## Methodology

Content dependent naming patterns form a dependency between HTML and its presentation.

Applying a content independent naming pattern, in a multi-class syntax, will modify the presentation without the need to add or change existing CSS.


**Part 1**

Component Based Design

### Development

Ordinarily, development can be defined as, "a state of constant growth or advancement", however the meaning is distorted by the words "growth" and "advancement" as they trigger subjective emotional responses. From a linguistic perspective the word "development" is similar to a homonym in that it can be defined either as an event or a process. In the context of this discussion, development is defined as a process that consists of multiple events.

### Front-end Web Development

Authoring reusable code in the format of 'modular CSS' within component based web applications, is currently a popular approach to front-end web development. The way in which CSS is used and how it is applied, is being questioned in the context of the "evolution of styling in JavaScript", indicating a postmodern stage of development. As the implementation of front-end development evolves, the questions I ask myself are: How did we get here? And, how does one apply a component based approach to front-end web development?

### Linear thinking

A mechanistic scientific view is an analytical, reductionist and linear-causal paradigm, in which the observed phenomenon is broken into parts, isolated from the whole and examined separately. Event orientated thinking interprets data by the causal chain of events, for example A → B . From this perspective, event [ A ] is the root cause of [ B ] .

### Non-linear thinking

Systems theory is a conceptual framework that can be used to explain and understand the complex interrelationships and interdependencies of sets of linked components that form a functioning whole. A system consists of a group of components that collectively represent an environment known as an interface, a user interface (UI) is an environment intended for operation by people. A systems view opposes the reduction of systems and criticizes the mechanistic scientific view. The totality, complexity and dynamics of a system are instead, emphasized. Systems thinking interprets data as a series of feedback loops, as all elements are perceived as interconnected in a pattern of complex relationships that can be non-intuitive and non-linear. Removing [ A ] could result in the system replacing it with [ C ] resulting in C → B = -A

### Page Based Design

From this perspective, a website is perceived as a collection of pages, each serving as the context for a particular set of components. The implementation of a page-based design, is a standard approach to front-end web development. However, this approach isn't scalable.

### Component Based Design

Component Based Design was influenced by the programming models that Object Oriented Programming (OOP) introduced. OOP introduced the concept of organised data structures as the basis of application development. "Object design is the drawing of boundaries between the logic of our application, and how we can then envisage the interaction of such logic." - source

A web application is a system of components.

Each component is independently developed and catalogued within a pattern library. After the components have met business, technical and UX requirements, they are grouped together within the context of a view or web page.

**Part 2**

### Describing System Components

Luca Alfaro, the Professor and Department Chair of the Computer Science Department at the University of California & Thomas Henzinger, the President of the Institute of Science and Technology in Austria, co-authored an academic article on system components, "[Interface Theories for Component Based Design](http://pub.ist.ac.at/~tah/Publications/interface_theories_for_component-based_design.pdf)", while studying at the University of California.

transferred terminology

1. component description
2. component interface description

### Class Name Dependence

The BEM naming pattern:

`block-name__elem-name_mod-name_mod-val`

A block name is authored and then applied to the outermost layer of HTML, thereafter, the element name is authored and applied to the child elements of the block. The block name is directly related to the type of content it contains.

`nav-bar`
`nav-bar__item`
`nav-bar__item`
`nav-bar__item`

A block name has a zone of dependency that starts at the level of application and extends inwards.
Component Description

### Component description

A component description defines a component in isolation and answers the question: what does it do? A content independent utility class is equivalent to a component description.

`.margin-lr-20 {`
  `margin-left: 20px;`
  `margin-right: 20px;`
`}`

Component Interface Description

Interface description

A component interface description defines a component in relation to the environment and answers the question: how can it be used? Interface descriptions are content independent reusable classes that establish containing blocks for structure with a zone of dependency that starts and ends at the same interface between the child elements it contains and the surrounding environment.

horizontal-inline-flex
.horizontal-inline-flex {
  position: relative;
  display: inline-flex;
  width: 100%;
}

Component interface descriptions & component descriptions are content independant, as such, the zone of dependency starts and ends at the same level they are applied.

Part 3

Naming Patterns
Naming Patterns

    Object Orientated
    Function Orientated
    Function Object Orientated

A naming pattern is a multidisciplinary data management technique

Object orientated and function orientated naming patterns are positioned at opposites ends of a continuum. Object orientated class names are defined in the same way a component interface is described, in relation to the environment. Function orientated class names are defined in the same way a component is described, in isolation. In the context of this discussion, naming pattern, naming convention and naming methodology are synonymous.
Object Orientated

The BEM naming methodology is a popular CSS naming convention and it is an example of a content dependant object orientated naming pattern. A BEM block level class derives its name from the content-type it expects to contain or be contained within. Element and modifier classes are prefixed with the parent block class name, thus forming a naming dependency that restricts adaptability and re-usability. The need to author new object orientated classes arises when changes to the HTML are required. BEM components are described in relation to the environment, using three class types.
block
__element
--modifier

.menu
.menu__item
.menu__item--link

<div class="menu">
    <span class="menu__item">
        <a class="menu__item menu__item--link"> ... </a>
    </span>
</div>
Function Orientated

Function orientated naming patterns are content independent, as classes are named in isolation of an environment. A function orientated class name can be derived from a single property and its value. The class name describes itself and answers the question, "what does it do?". Function orientated stylesheets only need to be authored once, as function orientated classes are immortal.
.function-a
.function-b
.function-c

.width-90-perc { width: 90%; }
.width-80-perc { width: 80%; }
.width-70-perc { width: 70%; }

<span class="menu__item width-X-perc">

</span>
Function Object Orientated

Function orientated and object orientated naming patterns should be authored independently and integrated into HTML using a multi-class syntax. In terms of the cascade, function orientated classes should have greater specificity and precedence over object orientated classes. Object orientated naming patterns such as BEM establish a directional relationship between HTML and CSS. Components made up of object orientated classes are reusable, however the object orientated classes are not.

Function orientated classes can extend existing components, allowing one to develop variations of a component without the need to author new styles. Authoring Function Object Oriented 'multi-class' HTML establishes the conditions for code re-usability.

The focus should be on the structure of HTML.

CSS already exists.

Function Object Orientated

FOO

Object Orientated

OO

Function Orientated

FO

Part 4

Syntax
Syntax

    Combining Components
    Class Types
    ReactJS

Combining Components

Components can be grouped together to form complex UI by changing the structure of the HTML.
❰
A
B
❱
HTML
<div class="calendar-wrapper">
    <div class="horizontal-inline-flex">
        <div class="cssr-card--row justify--space-between no-padding">
            <div class="nav-block">
                <span class="nav-block__icon">&#10096;</span>
            </div>
            <div class="horizontal-inline-flex">
                <div class="calendar-block min-h-initial no-border">
                    <div class="calendar-block__date"> A </div>
                </div>
                <div class="calendar-block min-h-initial no-border">
                    <div class="calendar-block__date"> B </div>
                </div>
            </div>
            <div class="nav-block">
                <span class="nav-block__icon">&#10097;</span>
            </div>
        </div>
    </div>
</div>
Total component interface descriptions = 1
Total component descriptions = 4
Total object orientated classes = 6
Class Types

Component interface descriptions are block level elements that establish a base structure for component descriptions. Component interface descriptions have content independent class names that are object orientated. Component descriptions have content independent class names that are function orientated.
1) Component Interface Descriptions
.horizontal-inline-flex {
  position: relative;
  display: inline-flex;
  width: 100%;
}
2) Component Descriptions
.justify--space-between
.min-h-initial
.no-padding
.no-border

BEM object orientated class names are content dependent.
3) Object Orientated Classes
.calendar-wrapper
.calendar-block
.calendar-block__date

.nav-block
.nav-block__icon

.cssr-card--row

These three class types are authored together in a function object orientated syntax ...
Component_D

Component__ID


Component__ID  Component_D

BEM-OO-class  Component_D


Component__ID  BEM-OO-class  Component_D

BEM-OO-class  Component__ID  Component_D

React

Function Object Orientated Application

Styles for styled-components are injected during runtime into the DOM, at the end of the head. These styles take precedence over global CSS. Utility classes should be collectively positioned at end of the cascade, such that specific properties of components can be overridden.

Method 1)

Apply a global class global-utility-class together with a styled component class.
class MyComponent extends React.Component {
  render() {
    // Attach the passed-in className to the DOM node
    return <div className={`${this.props.className} global-utility-class`} />;
  }
}

Method 2)

To develop variations of a styled component class call extend on the component.
// Button
const Button = styled.button`
  color: #888888;
  font-size: 16px;
  margin: 15px;
  padding: 5px 0;
  width: 100%;
  max-width: 180px;
  border: 2px solid #888888;
  border-radius: 2px;
`;

// extend Button
const MagentaButton = Button.extend`
  color: magenta;
  border-color: magenta;
`;

// extend Button
const BlueButton = Button.extend`
  color: #1193FF;
  border-color: #1193FF;
`;

render(
<div>
    <Button>Default Button</Button>
    <MagentaButton>Magenta Button </MagentaButton>
    <BlueButton>Blue Button</BlueButton>
</div>
);
source

Part 5

Structure

Structure

FOO Methodology

"The rules of logic are to mathematics what those of structure are to architecture."
Bertrand Russell
Structure

    The Visual Formatting Process
    BEM
    Normalize.css
    Modern Browser (User Agent) CSS
    Layout Mode Establishes Structure

The Visual Formatting Process

The W3C have defined a universe of rules that govern how CSS properties visually format HTML elements. The Visual Formatting Model is an algorithm that processes the document tree and displays it on visual media. During this process, each element within the document tree generates zero or more boxes, according to a box model. A box is rendered in relation to the edge of its containing block. Once rendered, a box can establish itself as a containing block for its descendants. A box can be given a positioning scheme in combination with a specific layout mode and its dimensions can be precisely defined or constrained.

Different types of boxes can be generated depending on the value of the display property. When the value of a box's display property is declared, the element is said to be at 'block-level'. The display property equates to the layout mode which is an algorithm that determines the position and the size of a box. After a box is generated it can be positioned by a positioning scheme. Applying a relative positioning scheme to a containing block, allow internal child elements to be positioned absolutely, relative to the parent container.
BEM

The following example is a demonstration of how to implement the BEM naming convention in terms of HTML structure and CSS presentation, as of 10th March 2018.
HTML
<body class="page">
    <div class="page__inner">
        <header class="header page__header">
            <button class="button header__button">
            </button>
        </header>
        <footer class="footer page__footer">
        </footer>
    </div>
</body>
CSS
.page__inner {
  margin-right: auto;
  margin-left: auto;
  width: 960px;
}

.page__header {
  padding: 20px;
}

.page__footer {
  padding: 50px;
}

.button {
  font-family: Arial, sans-serif;
  text-align: center;
  border: 1px solid black;
}

.header__button {
  margin: 30px;
  position: relative;
}

The example displays as such:

The BEM methodology places great importance on how accurately the name of a selector describes the entity it represents. There is very little documentation on the establishment of containing blocks or what CSS properties can be used to reinforce the function of each BEM entity.

This is strange.
Modern Browser (User Agent) CSS

The manner in which the UI is structured should echo the principles of the W3C visual formatting modal. Establishing properly formatted containing blocks increases browser compatibility and allows one to more accurately control the position and size of elements.

Earlier versions of Normalize.css contained the following:
Normalize.css
/* HTML5 display definitions
========================================================================== */

article,
aside,
details,
figcaption,
figure,
footer,
header,
main,
menu,
nav,
section,
summary {
    display: block;
}

This update to Normalize.css removed the HTML5 display definitions, however, the following elements are by default, set to display: block; within modern browsers as of 10th March 2018.
(User Agent) CSS
article, aside, details, div, dt,
figcaption, footer, form, header,
hgroup, html, main, nav, section,
summary {
    display: block;
}

If the following CSS is added:
article, aside, details, div, dt,
figcaption, footer, form, header,
hgroup, html, main, nav, section,
summary {
    display: initial !important;
}

The layout mode of the elements will be set to their initial value. The display property is not set by default, as such, the basic structure is removed and the BEM example would display as such:

The (User Agent) CSS establishes the structure within the BEM example.
<block-level>
    <block-level>

    </block-level>
    <block-level>

    </block-level>
</block-level>
Layout Mode Establishes Structure

The layout mode of .page__inner, declared within the (User Agent), in combination with the BEM styles margin-left: auto; margin-right: auto; center align the element.
(User Agent) CSS
div {
  display: block;
}
BEM CSS
.page__inner {
  margin-right: auto;
  margin-left: auto;
  width: 960px;
}
(User Agent) + BEM
.page__inner {
  display: block;
  margin-right: auto;
  margin-left: auto;
  width: 960px;
}

The presentation and structure of a component should not be dependent on User Agent (CSS). Robust, independent and adaptable components should be developed without User Agent styles.

Part 6

Containing Block
Extrapolation of the Visual Formatting Modal

Declaring a positioning scheme and a specific layout mode establishes a base structure from which to develop further. I have assumed a box-model of border-box;
<div class="primary-menu">
    <div class="primary-menu__content max-width--1024">

    </div>
</div>
<div class="containing-block">
    <div class="containing-block component-description">

    </div>
</div>

Containing blocks establish a base structure and utility classes manipulate the presentation of existing object orientated component classes in order to reuse code.
Complexification & Concluding Thoughts

CSS controls the presentation of HTML in a uni-directional manner. Properties and property values determine how elements will be presented and how they interact in relation to other elements. CSS is made visible by HTML.

Within the CSS2 paradigm, layout configuration is controlled at the same level the properties are applied. Child elements do not inherit properties that control their layout and position, with the exception of tables. Within the CSS3 paradigm, layout configuration of child containers is controlled by the properties and property values declared at a parent level. The BEM methodology emphasizes equal specificity, however, the CSS3 paradigm requires parent → child interface descriptions.

The W3C began the development of Flexbox in 2011. On the 10th of August 2017, Bootstrap announced their first beta release of Bootstrap4 with Flexbox being used as the base layout mode and primary grid system. On the 19th of October 2017, the W3C released a document describing Flexbox as, "a CSS box model optimized for user interface design". Developing layouts that combine CSS Grid and Flexbox will setup the conditions for further evolution.

The function of a front-end web developer has remained the same, however, the development process has complexified. Modern web applications have intricate requirements that need to be satisfied in the context of competitive deadlines and high expectations. Although front-end web development is a process, it is unfortunately judged in a single event.

