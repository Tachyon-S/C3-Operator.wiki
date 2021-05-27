# Helpful Structures
We first define the following helpful structures.
### VERTEX_INFO_1
| Datatype | Length  |  Name |  Value |  Comments |
|----------|---------|-------|--------|--------|
|Float | | x position coordinate| | |
|Float | |y position coordinate | | |
|Float | |z position coordinate | | |
| Float| |u position coordinate | | position coordinate in texture image|
| Float| |v position coordinate | | position coordinate in texture image|
|Int32 | | | 0 | Unknown !! |
| Int32 | | First Bone Index | | |
|Int32  | |Second Bone Index | | |
|Float | | First Bone weight| | |
|Float | | Second Bone weight| | |

### VERTEX_INFO_2
| Datatype | Length  |  Name |  Value |  Comments |
|----------|---------|-------|--------|--------|
|Float | | x position coordinate| | |
|Float | |y position coordinate | | |
|Float | |z position coordinate | | |
| Array Byte[ ] | 36 | | | Unknown !! |
| Float| |u position coordinate | | position coordinate in texture image|
| Float| |v position coordinate | | position coordinate in texture image|
|Int32 | | | 0 | Unknown !! |
| Int32 | | First Bone Index | | |
|Int32  | |Second Bone Index | | |
|Float | | First Bone weight| | |
|Float | | Second Bone weight| | |


### FACE_INFO
| Datatype | Length  |  Name |  Value |  Comments |
|----------|---------|-------|--------|--------|
|Int16| | First Vertex Index| | |
| Int16| | Second Vertex Index| | |
| Int16| |Third Vertex Index | | |

### BONE_INFO
| Datatype | Length  |  Name |  Value |  Comments |
|----------|---------|-------|--------|--------|
| Array Byte[ ] | 48 | | | Unknown !! |
| Float| | x position coordinate | | |
|Float | |y position coordinate  | | |
|Float | |z position coordinate  | | |
| Int32| | | | Unknown !! |

# C3 Structure

| Datatype | Length  |  Name |  Value |  Comments |
|----------|---------|-------|--------|--------|
|  String  | 16  | |    MAXFILE C3 [number]   |  the number is not important |
|  Sections |   |   |   |  Check the definition below |

A Section starts with 
| Datatype | Length  |  Name |  Value |  Comments |
|----------|---------|-------|--------|--------|
| String  | 3  |  Section Type |  "PHY" or "MOT" |   |
|  Byte |   |  Subtype |   |  PHY is either 0x34 or 0x20 |
|  Int32 |   |  Section Size |   | Use it in the parsing process to jump to the next section address  |
| Section Information | | | | Depends on the section type. Check below |

PHY section information
| Datatype | Length  |  Name |  Value |  Comments |
|---|---|---|---|---|
|  Int32 |   | Section Name Length  |   |   |
|  String | Section Name Length    |  Section Name |   |   |
| Int32  |   |   | 2 if ```Section Name = "v_body"``` otherwise 0  |  Unknown !! |
|  Int32 |   |  Vertices Count |   |   |
|  Int32 |   |  Vertices of Type 2 Count  |   | Suspicious!!  |
| Array VERTEX_INFO[ ]  |  Vertices Count +<br>Vertices of Type 2 Count |  Vertices |   | ```VERTEX_INFO``` is ```VERTEX_INFO_1``` if ```subtype=0x34```.<br>```VERTEX_INFO```  is ```VERTEX_INFO_2``` if ```subtype=0x20```|
|  Int32 |   | Faces Count  |   |   |
|  Int32 |   | Faces of Type 2 Count  |   | Suspicious!!  |
| Array FACE_INFO[ ]  | Faces Count +<br>Faces of Type 2 Count | Faces  |   |   |

MOT section information
| Datatype | Length  |  Name |  Value |  Comments |
|---|---|---|---|---|
|Int32 | | Bones Count| | |
| Int32| | | | Unknown !! |
|String | 4| | "KKEY" or ...| Related to animation probably|
| Int32 | | | | Unknown !! |
|Array BONE_INFO[ ] | Bones Count| | | |
| Float | | | | Unkwon !! |
| Float | | | | Unkwon !! |

