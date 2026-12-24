# 200 signed papers into a database

**Consulting case study, individual, 2026**

Data modelling · document management · workflow design

I prepared this case for a selection process in a company that makes software for life sciences. I had to understand a customer, design the solution, configure it and present it with a live demo. It is the same kind of problem as my thesis: papers that need to become data.

The customer and all its data are fictional. This is my own design, without the statement of the exercise. In the slides I also removed the name of the company from the headers, and the sample document that they gave me.

## The presentation

**[See the 12 slides (PDF)](docs/slides.pdf)**. After them I did a live demo.

<a href="docs/slides.pdf"><img src="images/slides.jpg" alt="Four slides: the situation of the customer, the relationship between document and plant, the fields of a plant, and the import workflow" width="760"></a>

The small screenshots in the slides are from my own configuration for the demo.

## The situation

A pharmaceutical company is growing and has several manufacturing plants. Each plant keeps its approved documents on paper, signed by hand. There are 200 of them, and there is no digital list of the plants either.

## The data model

One relationship is at the centre of everything: a document **belongs to** a plant.

```mermaid
erDiagram
    MANUFACTURING_PLANT ||--o{ DOCUMENT : has
    DOCUMENT ||--|{ SIGNATORY : "was signed by"
    USER ||--o{ MANUFACTURING_PLANT : "is head of"
    MANUFACTURING_PLANT {
        text name UK
        text code UK
        text address
        text city
        picklist country
        picklist status
        picklist function
    }
    DOCUMENT {
        date original_effective_date
    }
    SIGNATORY {
        text name
        text role
        date signed_on
    }
```

| Decision | Why |
|---|---|
| The plant has a code, not only a name | Names change. The code stays. |
| The head of the plant is a user, not a text | It has to be a real person of the system. |
| Plants are never deleted, only marked as inactive | Their documents still exist. |
| The original date and the signatures are kept as data | If not, the system would only know the day of the import, and the real history would be lost. |
| These fields exist only in the imported documents | New documents are signed inside the system and do not need them. |

## The workflow

The documents were already approved, years ago. So the check must be light: is this scan the right one, and is the data correct? It is not a new review.

```mermaid
flowchart LR
    A[Draft] --> B[Import check]
    B -->|electronic signature| C[Effective]
    B -->|reason required| D[Import error]
    D -->|corrected, checked again| B
```

The documents go in batches by plant, up to 100 each time, and to a group of reviewers instead of one person, so the work is shared.

## What I would ask before building it

- Do you already have a way of naming the plants?
- Is the head of a plant always one person?
- Do all the documents have three signatures, or does it change?
- If a document fails many times, who decides what to do with it?
- Can a document belong to more than one plant?

The last one matters most, because the answer changes the model.
