
The goal of this implementation guide is to provide observability of the use of AI in the production or manipulation of health data. To the end user, this means that in some way they can determine first that AI was involved and then discover more information about the AI and its usage. From this, we can understand that there are two levels of observability and multiple factors that can be observed within the second level. 

- 1st Level Observability: **Labeling** - this provides the indication that AI was involved in some way with the data. It provides no details about AI's involvement, but gives an indication that the end user might wish to investigate further. This level is intended to be lightweight, not adding significant bloat to the payload or requiring additional lookups on the part of the client system. For this, this guide details the use of Security Labels (see [Labeling](#labeling) below). **This level is the baseline requirement of this guide: every AI-influenced Resource SHALL be labeled.**
- 2nd Level Observability: **Provenance** - there are a number of details that might be of interest to the end user about what and how AI was used, the [AI Observability Factors](#ai-observability-factors) would be recorded using `Provenance`, `Device`, and `DocumentReference`. **This level is optional in this guide: Provenance is recorded when the use-case, policy, or another profile needs those details.**

### Conformance summary

- Any Resource **SHALL** have the code `AIAST` in `.meta.security`. The code `AIAST` in `.meta.security` on any Resource [indicates that AI produced or manipulated](#labeling) the Resource
  - Any Resource element **MAY** also have the element-level extension `inline-sec-label` marking. The `inline-sec-label` [indicates which elements the AI touched](#element-label-within-a-resource); the Resource-level `AIAST` label is still required
- Use of AI **MAY** be [indicated in more detail](#provenance) using a `Provenance` Resource conforming to the [AI Provenance profile](StructureDefinition-AI-Provenance.html).
  - Provenance can indicate whole Resource or element-level within a Resource.
  - Provenance can reference all the data given to the AI system `Provenance.entity` elements.
- The AI system **MAY** be [described using `Device` Resource](#defining-the-ai-system) conforming to the [AI Device profile](StructureDefinition-AI-Device.html)
- The AI model **MAY** be [described using `DocumentReference` Resource](#the-model-card) conforming to the [AI DocumentReference profile](StructureDefinition-AI-ModelCard.html)
- The Prompt given to the AI **MAY** be [recorded using `DocumentReference` Resource](#context-of-ai-usage) conforming to the [AI DocumentReference profile](StructureDefinition-AI-InputPrompt.html)
{: .grid}

Because Provenance is optional, a Consumer **SHALL NOT** rely on the absence of Provenance to conclude that AI was not involved. The `.meta.security` label is the authoritative, always-present indicator.

**Note:** that both Security Labels and Provenance can be applied at the whole Resource level or at the Element level within a resource.

<div class="stu-note">
The use of labeling to achieve 1st level observability provides the end user or client system with a useful indicator of AI involvement without resulting in significant bloat in the payload. The presence of a label can tell the user or system that they might want to look for a Provenance resource that will provide more details.
</div>

### Technical Actors

The Technical Actors defined in this IG are abstract technical roles that have responsibility defined in this IG. These abstract Technical Actors would be implemented in a variety of systems. The AI is important to the overall use-case but is outside the scope of constraints in this IG. The FHIR resources (clinical content) and Patient are also outside the scope of this IG, but are important to the overall use-case. The Technical Actors are:

- **Transparency Creator**: The actor that adds the label, and that creates the Provenance where more detail is needed. This actor **SHALL** apply the label to every AI-influenced Resource, and **MAY** create Provenance. The labeling and Provenance are compliant with the requirements of this IG.
- **Transparency Consumer**: The actor that reads the label, and that uses the Provenance where it is available. This actor **SHALL** be able to recognize the label, and **MAY** use Provenance when present. This actor expects the labeling and Provenance to be compliant with the requirements of this IG, but it **SHOULD** be robust to reasonable deviations.

<figure>
{%include actors.svg%}
<figcaption><b>Figure: Actor Diagram</b></figcaption>
</figure>
<br clear="all">

### AI Observability Factors

Beyond 1st level observability, there are a number of factors that the end user or client system might be interested in knowing about. These factors can be broken down into 3 categories:

1. AI Model(s) - definition of the AI(s) used (see [Defining the AI](#defining-the-ai-system)) 
  - Name and version of the AI system
2. Model-Card - details about the AI algorithm / model (see [The Model-Card](#the-model-card))
  - Organization that produced the model
  - Data set used in training the model(s)
  - ...
3. Context - input data provided to the AI to produce or manipulate outputs (see [Context of AI Usage](#context-of-ai-usage))
  - Prompts, including system and user prompts
  - Patient data, such as health records
  - Reference input, such as clinical practice guidelines
  - ...
4. Oversight - the interactions between AI(s), human(s), and system(s)
  - Human reviews (human-in-the-loop)
  - ...

#### Discovering that AI was used

Data conforming to this guide always carries a label, so inspecting `.meta.security` is the definitive method of determining that AI was involved. Where Provenance has been recorded, it additionally explains how the AI was used. Provenance is not necessarily recorded for every AI-influenced Resource or element. A profile might require that it be recorded, and it might also be recorded where nothing requires it.

##### Using the label (always available)

For a given FHIR Resource, a Resource that has been influenced by AI **SHALL** have the `.meta.security` element populated with the `AIAST` code. Checking this element requires no additional query and no Resource-type specific processing, and is the reliable way to determine AI involvement. See details below.

##### Using Provenance (available when recorded)

For a given FHIR Resource (e.g. Observation with id of 1234), a search on Provenance.target for the value of your FHIR Resource will indicate all Provenance. Further refine that search to only AI Provenance, i.e. those with an agent in the role `Artificial-Intelligence`, which the [AI Provenance profile](StructureDefinition-AI-Provenance.html) requires. (FHIR R4 defines no `reason` search parameter on Provenance.)

> GET [base]/Provenance?target=Observation/1234&agent-role=http://terminology.hl7.org/CodeSystem/AIdeviceTypeCS|Artificial-Intelligence

If results are returned, the Provenance will explain how AI was used. See details below.

> ⚠️ Because Provenance is optional in this guide, an empty result does **not** mean AI was uninvolved. It only means no Provenance detail was recorded. Use the `AIAST` label to determine AI involvement.

### Labeling

Labeling is the mandatory foundation of this guide. A label identifies the Resource or element that AI produced or manipulated. It does not convey the level of that influence, or any details about how the AI was used. Labeling is very light weight and does not add significant bloat to the payload or require additional lookups. A client system that needs more than the fact of AI involvement **MAY** fetch the Resource's Provenance, where one has been recorded.

>💡 Tip
>
> The label is what lets any system quickly and easily identify Resources, or elements inside a Resource, that have been produced or manipulated by AI - without needing to know the Resource type or issue a second query.

Labeling (also called [Security Labels](https://hl7.org/fhir/security-labels.html)) uses the FHIR [Resource definition](https://hl7.org/fhir/resource.html) `.meta.security` element that is at the top of all Resources, and as such can be found without Resource type specific processing. The use of security labeling follows the purpose for security labeling, as the domain of security covers protections against risks to Confidentiality, Availability, and Integrity (see [Healthcare Privacy and Security Classification System (HCS) vocabulary](https://hl7.org/fhir/security-labels.html#hcs)). In this case focusing on [Integrity](https://terminology.hl7.org/ValueSet-v3-SecurityIntegrityObservationValue.html) is defined as completeness, veracity, reliability, trustworthiness, and provenance. In the case of AI Transparency we want to mark the AI participation to convey reliability, trustworthiness, and provenance.

Within the [Integrity Security Tags Vocabulary](https://terminology.hl7.org/ValueSet-v3-SecurityIntegrityObservationValue.html) is [AIAST - Artificial Intelligence Asserted](https://terminology.hl7.org/CodeSystem-v3-ObservationValue.html#v3-ObservationValue-AIAST) as a broad concept of any influence by any kind of artificial intelligence. Note: There is also [DICTAST - Dictation asserted](https://terminology.hl7.org/CodeSystem-v3-ObservationValue.html#v3-ObservationValue-DICTAST) for when dictation, which might be AI driven, has been involved in translating dictation to data; DICTAST is not included in this IG.

```mermaid
classDiagram
    class Resource {
        <<FHIR Resource>>
        id
        meta.security = AIAST
        ...
    }
```

#### Resource label

A Resource label indicates that at least some part of the Resource was produced or manipulated by AI. It does not indicate how much of the Resource was affected, or which parts of it.

A Resource that conforms to this guide and that has been influenced by AI in any way **SHALL** carry the appropriate label in `.meta.security`. This applies whether the AI produced the entire Resource or only a single element within it. Applying the label consistently in this way means that all AI-influenced Resources are identifiable by the same lightweight method.

- [Example Observation with AI Assisted security labels](Observation-glasgow.html)

The key portion of that Resource is the following meta.security element holding the `AIAST` code. `AIAST` is an HL7 Observation value for metadata that indicates that AI was involved in producing or manipulating the data or information.

The `AIAST` code does not provide contextual indications, like for example if a clinician was involved in the use of the AI, or reviewed the output of the AI. Neither does it indicate the extent of the AI involvement. When it is useful to show exactly which elements the AI produced or manipulated, the Resource label is combined with element level labeling (see [Element label within a Resource](#element-label-within-a-resource)).

```json
{
  "resourceType" : "Observation",
  "id" : "glasgow",
  "meta" : {
    "security" : [
      {
        "system" : "http://terminology.hl7.org/CodeSystem/v3-ObservationValue",
        "code" : "AIAST",
        "display" : "Artificial Intelligence asserted"
      }
    ]
  },
  "text" : {
    ...
```

#### Element label within a Resource

An Element label will indicate that an element or a few elements within a Resource were produced or manipulated by AI, but not the whole Resource.
Use when components of an example were authored by AI, but not the whole Resource.

meta.security holds a code defined in [DS4P Inline Security Labels]({{site.data.fhir.ds4p}}/inline_security_labels.html) - `PROCESSINLINE`, and the `inline-sec-label` extension is on each element that was produced or manipulated by AI to indicate it is an AI asserted value. The `AIAST` code will be in the `.meta.security` element of the Resource also.

- [DiagnosticReport with Inline AI Security Labels](DiagnosticReport-f202.html)

One of the key portions of that Resource is

```json
  "conclusionCode" : [
    {
      "extension" : [
        {
          "url" : "http://hl7.org/fhir/uv/security-label-ds4p/StructureDefinition/extension-inline-sec-label",
          "valueCoding" : {
            "system" : "http://terminology.hl7.org/CodeSystem/v3-ObservationValue",
            "code" : "AIAST",
            "display" : "Artificial Intelligence asserted"
          }
        }
      ],
      "coding" : [
        {
          "system" : "http://snomed.info/sct",
          "code" : "428763004",
          "display" : "Staphylococcus aureus bacteraemia"
        }
      ]
    }
  ]
```

### Provenance

There are a number of observability factors beyond simple labeling that are of interest to end users and downstream systems. Chief among these is the nature of the AI itself. The user would like to understand what algorithm / model was used, who developed it, how it was trained, any certifications it has, and so on... To do this, the guide outlines the use of the Provenance resource, which can then be linked to Device and DocumentReference to point to a Model-Card.

Recording Provenance is **optional** in this guide, and is driven by need - a use-case, an organizational policy, a regulation, or another implementation guide might require it. When Provenance is recorded, it **SHALL** conform to the [AI Provenance profile](StructureDefinition-AI-Provenance.html), and the Resources it targets **SHALL** still carry the `AIAST` label. Provenance supplements the label; it does not replace it.

>💡 Tip
>
> Use Provenance when the fact of AI involvement is not enough, and the record needs to show which AI was used, how it was used, what it was given as input, and who oversaw it.

The overall Provenance model is shown below:

```mermaid
classDiagram
    direction TB
    class Resource {
        <<Any FHIR Resource>>
        id
        meta.security = AIAST
        ...
    }

    class Provenance {
        <<Provenance (AI-Provenance Profile)>>
        target : Reference resource created/updated
        occurred : When
        reason : `AIAST`
        agent : Reference to AI Device
        agent : Reference to human-in-the-loop
        agent : References to other agents involved
        entity : References to Input-Prompt DocumentReference
        entity : References to Model-Card DocumentReference
        entity : References to other FHIR data used
    }

    class Device {
        <<Device (AI-Device Profile)>>
        id
        identifier
        type = "Artificial-Intelligence"
        extension : Specific kind of AI
        modelNumber
        manufacturer
        manufactureDate
        deviceName
        version
        owner
        contact
        url
        safety
        extension : model-card
    }

    class DocumentReferenceModelCard {
        <<DocumentReference (AI-ModelCard Profile)>>
        id
        type = AImodelCard
        category = AIModelCardMarkdownFormat  | AImodelCardCHAIformat
        description
        version
        data / url = codeable model-card details
    }

    class DocumentReferenceInputPrompt {
        <<DocumentReference (AI-InputPrompt Profile)>>
        id
        type = AIInputPrompt
        description
        version
        data / url = codeable Input-Prompt details
    }

    Resource <-- Provenance : "Provenance.target"
    Provenance --> Device : "Provenance.agent.who"
    Device --> DocumentReferenceModelCard : "Device.extension.model-card"
    Provenance --> DocumentReferenceModelCard : "Provenance.entity.what"
    Provenance --> DocumentReferenceInputPrompt : "Provenance.entity.what"
```

Further described below...

#### Provenance Profile

The  [Provenance profile](StructureDefinition-AI-Provenance.html) provides clear ways to define:

- The AI System details - `Provenance.agent` described with a Device conforming to the `AIDevice` profile identified with the `role` of `Artificial-Intelligence`
- The Model-Card details - `Provenance.entity` with a role of `derivation` pointing to a DocumentReference conforming to the `AIModelCard` profile
- The Prompts - `Provenance.entity` with a role of `derivation` pointing to a DocumentReference conforming to the `AIInputPrompt` profile
- The FHIR Resources that were provided to the AI - all the other `Provenance.entity`
- When the AI was used - `Provenance.occurred`
- Who else was involved, such as human overseers, other systems, and so on - `Provenance.agent`
- The FHIR Resources that were created or updated by the AI - `Provenance.target`

##### Resource-level

As with labeling, a Provenance can point at a whole Resource. In this way one can carry details in the Provenance, such as what AI was used and how.

- [Example Provenance of AI authored Lab Observation](Provenance-AI-Contributed.html)

##### Element-level

Provenance can be just about some elements within a Resource. This is a supported use of Provenance, but it is especially important for AI use-cases. The support comes from extensions added to the extension-registry and explained in later versions of FHIR. The Provenance.target **SHALL** point at a specific element(s) within the targeted resource using the [target element extension](http://hl7.org/fhir/StructureDefinition/targetElement) or [target path extension](http://hl7.org/fhir/StructureDefinition/targetPath).

- [Example Provenance of AI Authored an element in a Resource](Provenance-AI-Authored-Element.html) indicates that AI only authored the `Procedure.followup.text` element.

#### Defining the AI System

The AI system is described in a FHIR Device resource, which is [profiled](StructureDefinition-AI-Device.html). The Device.type MUST be `Artificial-Intelligence`. There is an extension to hold more specific kinds of AI. There is an extension to point at a Model-Card if this Device is always used with that Model-Card. The Device resource referenced in a Provenance resource that describes the AI involvement in the creation or manipulation of the data.

- [Profiled Device to describe AI system](StructureDefinition-AI-Device.html)
- [Profile of Provenance describing AI as involved](StructureDefinition-AI-Provenance.html)
- [Example AI System as a Device](Device-TheAI.html)

#### The Model-Card

The Model-Card encoding is defined by other standards organizations, and have distinct mime-type. To encode a Model-Card the DocumentReference resource is used. To make this more clear and searchable we define a [codeSystem](CodeSystem-AIinputsCS.html) that has some codes to be used to identify that the DocumentReference is specifically an AI Model-Card or an AI Input Prompt

The industry is converging around standards for providing AI instructions and settings, generally called Model-Cards. Several different standards are emerging, including [Hugging Face](#hugging-face-markdown) and [CHAI Model Cards](#chai-applied-model-cards-xml). This guide does not enforce any particular Model-Card, but does show how to encode any Model-Card in a [AI Model-Card profiled DocumentReference](StructureDefinition-AI-ModelCard.html), and these would be referenced in a [AI profiled Device](StructureDefinition-AI-Device.html) or within the [Provenance](StructureDefinition-AI-Provenance.html).

This specification supports two model-card standards at this time, but recognize that there might be updates and new standards in the future. The choice of which model-card standard to use is up to the implementer, and this guide does not enforce any particular model-card standard.

- [Profile of DocumentReference to carry a Model-Card](StructureDefinition-AI-ModelCard.html)
  - [Example DocumentReference Hugging Face Model-Card](DocumentReference-ModelCard-sample-huggingface-attached.html)
  - [Example DocumentReference CHAI Model-Card](DocumentReference-ModelCard-sample-CHAI-attached.html)
- [Extension for including the Model-Card in a Device](StructureDefinition-aitransparency.modelCardDescription.html)
  - [Example Device with attached Model-Card](Device-Attached-ModelCard.html)

##### Hugging Face Markdown

The Hugging Face Model-Card is a combination of YAML that defines in codeable terms the details, and a Markdown that describes it in narrative. Given that Markdown can carry YAML, the overall object is Markdown.

Example Model-Card from [https://github.com/huggingface/huggingface_hub/tree/main/tests/fixtures/cards](https://github.com/huggingface/huggingface_hub/tree/main/tests/fixtures/cards)

Here is an example given:

```markdown
---
language:
- en
license:
- bsd-3-clause
annotations_creators:
- crowdsourced
- expert-generated
language_creators:
- found
multilinguality:
- monolingual
size_categories:
- n<1K
task_categories:
- image-segmentation
task_ids:
- semantic-segmentation
pretty_name: Sample Segmentation
---
```

The example above is encoded in a [DocumentReference with Model-Card encoded inside](DocumentReference-ModelCard-sample-huggingface-attached.html)

##### CHAI Applied Model-Cards XML

The [Coalition for Health AI (CHAI) Applied Model Card](https://www.chai.org/workgroup/applied-model) utilizes XML encoding and PDF rendering.

An example from the [CHAI Github Examples](https://github.com/coalition-for-health-ai/mc-schema) is included here in multiple DocumentReference formats:

- [Example DocumentReference linked to a web repository where the Model-Cards exist](DocumentReference-ModelCard-sample-CHAI-web.html)
- [Example DocumentReference with Model-Card encoded using FHIR Binary resources](DocumentReference-ModelCard-sample-CHAI-binary.html)
- [Example DocumentReference with Model-Card encoded inside](DocumentReference-ModelCard-sample-CHAI-attached.html)

Note that these are all the same example Model-Card, just encoded different ways depending on the needs. These three encoding methods are available for the HuggingFace format as well. Note that in the case of CHAI format, these examples include both the XML and the PDF rendering of the same as different .content entries.

#### Context of AI Usage

When using an AI it is necessary to supply it with certain inputs. These inputs very based on the AI involved, but the industry generally refers to these inputs as the "prompt" (especially in the case of Generative AI). 

>💡 Tip
>
> Use when the record needs to show the data inputs, such as to understand what data the AI had to inference on, vs what data was not provided.

There are different kinds of prompts supplied, including but not limited to:

- **System Prompt:** Instructions to the AI on what to do and how to handle user inputs. These can also include reference information, such as clinical practice guidelines, drug interaction databases, treatment protocols, and evidence-based medicine resources that will enhance the AI decision-making. 
- **User Prompt:** Input from the user. This often includes the question to answer or problem to solve. In many cases this is a templated text that allows for the inserting of additional data (note some systems allow other prompt types to include files as additional data). This additional data can include patient demographics, clinical notes, laboratory results, imaging data, and other health data that will be useful to the AI decision-making.

In general, inputs **SHOULD** be captured using a [Input-Prompt DocumentReference](StructureDefinition-AI-InputPrompt.html) linked through the Provenance, but when specific clinical data is involved those Resources would be indicated as additional `Provenance.entity` elements.

> Note
>
> There is significant variation in what and how AI systems inputs are supplied, however capturing those inputs **SHOULD** remain relatively consistent.

#### Context Examples

The context documents all inputs involved in AI processing.

One useful thing to record is the prompt(s) given to the AI. This prompt(s) can be very important to the output, and the interpretation of the output. The prompt(s) is recorded as an attachment, using the [Input-Prompt DocumentReference](StructureDefinition-AI-InputPrompt.html), and using a code as defined above

- [Input Prompt to create a Patient](DocumentReference-Input-Prompt-create-patient.html)

The first example is just showing the encapsulating mechanism. The Second example is a prompt that might be used to have the AI create a given Patient resource that meets the input requirements.

- [Provenance of creating a Patient from Input Prompt](Provenance-AI-generated-patient-resource.html)
- [Patient resource created](Patient-a1b2c3d4-e5f6-7890-abcd-ef1234567890.html)

#### Full Provenance example

[This is a full example](Provenance-AI-full-lorem-ipsum.html) of how to capture the AI process in FHIR.

- Two outputs that this Provenance resource is documenting:
  - an Observation resource (e.g., lab result)
    - with Observation.interpretation being attributed to this Provenance
  - a CarePlan resource (e.g., follow-up care plan)
- Two agents
  - a verifier (human) who verifies the AI output
  - an author (AI system) who generated the output
- Two entities that were clinical resources provided to the AI system
  - a DocumentReference resource (e.g., patient summary)
  - an Observation resource (e.g., lab result)
- One entity that is a PlanDefinition resource (e.g., care plan definition)
- One entity that is the AI Input Prompt
  - Where the Input Prompt is a DocumentReference resource that contains the input prompt provided to the AI system.
  - Where the Input Prompt is a contained resource in the Provenance resource.
  - Where the Input Prompt is associated with the clinician which provided it

### Security and Privacy Considerations

- The Input Prompt and Context might contain sensitive information, such as patient data, and **SHOULD** be protected accordingly.
- The Model-Card if it contains sensitive information about the AI model that **SHOULD** not be public.
