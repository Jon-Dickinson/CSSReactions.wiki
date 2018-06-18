***


# [CSS Reactions](https://www.cssreactions.com)


***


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

_transferred terminology_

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

### Component Interface Description

A component interface description defines a component in relation to the environment and answers the question: how can it be used? Interface descriptions are content independent reusable classes that establish containing blocks for structure with a zone of dependency that starts and ends at the same interface between the child elements it contains and the surrounding environment.

`.horizontal-inline-flex {`
  `position: relative;`
  `display: inline-flex;`
  `width: 100%;`
`}`

Component interface descriptions & component descriptions are content independant, as such, the zone of dependency starts and ends at the same level they are applied.

**Part 3**

(work in progress)

