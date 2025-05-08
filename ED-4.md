## Product Architecture

---

### Activity 2.1: Functional Clustering

Subsystems Identified:
- Identifying Unit
- Plucking Unit
- Storing Unit

---

### Activity 2.2: Subsystem List

| SL. No. | Subsystem          |
|--------:|--------------------|
| 1       | Identifying Unit   |
| 2       | Plucking Unit      |
| 3       | Storing Unit       |

---

### Activity 3: Interaction Details

#### Interaction Matrix

| From \ To     | Identifying Unit | Plucking Unit | Storing Unit |
|---------------|------------------|---------------|---------------|
| **Identifying Unit** | -                | ✔ (Spatial)    |               |
| **Plucking Unit**     | ✔ (Spatial)      | -             | ✔ (Material)  |
| **Storing Unit**      | ✔ (Spatial)      |               | -             |

#### Data Interaction:
- No explicit data transfer between subsystems mentioned (`-` for all)

#### Material Interaction:
- Material transfer occurs from **Plucking Unit → Storing Unit**

---

> ✔ = Interaction Exists  
> - = No Interaction  
> Types of Interactions: Spatial, Data, Material
