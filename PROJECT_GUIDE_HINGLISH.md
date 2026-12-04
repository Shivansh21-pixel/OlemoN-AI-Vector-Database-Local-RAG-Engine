# OlemoN Vector Database — Hinglish Project Guide

Yeh guide project ko simple Hinglish mein samjhati hai. Iska use project demo, revision aur interview preparation ke liye kar sakte ho.

## 1. Project ek line mein

OlemoN ek educational vector database hai jo C++ mein bana hai. Yeh text/concepts ko vectors ke form mein represent karke similar items dhoondhta hai. Isme HNSW, KD-Tree aur Brute Force algorithms compare hote hain, aur Ollama ke through documents par RAG-based Q&A bhi hota hai.

## 2. Vector database kya hota hai?

Normal database exact values match karta hai, jaise `name = "Asha"`. Vector database meaning ke hisaab se similar cheezein dhoondhta hai. Text ko numbers ki list, yaani **embedding/vector**, mein badla jaata hai. Query ka vector aur saved vectors compare karke nearest matches return hote hain.

Is repo mein do alag data paths hain:

- **Demo vectors:** 16 dimensions ke hand-crafted vectors. Ye Search tab aur scatter plot ke liye hain. Inki categories CS, Math, Food aur Sports hain.
- **Document vectors:** Ollama ka `nomic-embed-text` model text ke embeddings banata hai (aam taur par 768 dimensions). Ye Documents tab aur Ask AI/RAG mein use hote hain.

Demo vectors aur document embeddings alag databases/indexes mein hain. Scatter plot demo vectors aur document titles ke visualization proxies dikhata hai; yeh asli 768D document embedding ka PCA chart nahi hai.

## 3. Project ka architecture

```text
Browser UI (index.html)
    │ HTTP requests: localhost:8080
    ▼
C++ backend (main.cpp + httplib.h)
    ├── Demo VectorDB: HNSW / KD-Tree / Brute Force
    ├── DocumentDB: HNSW index over Ollama embeddings
    └── Ollama HTTP client: localhost:11434
           ├── nomic-embed-text: text → embedding
           └── llama3.2: prompt → generated answer
```

Backend ko project folder se `db.exe` ke roop mein run karna hota hai. Frontend `http://localhost:8080` se serve hota hai aur API bhi isi server par chalti hai. Seedha HTML file double-click karke kholne se backend start nahi hota.

## 4. Main features

### Search tab

Query ko app ek demo 16D vector mein badalta hai aur selected algorithm se nearest demo items search karta hai. Top-K control kitne matches chahiye woh set karta hai. Cosine, Euclidean aur Manhattan metrics mein se choose kar sakte ho. Search latency, matching items, benchmark aur HNSW layers bhi yahan dikhte hain.

> Demo query embedding ek lightweight keyword/category mapping hai. Yeh Ollama ka semantic embedding nahi hai. Isliye Search tab ko document RAG ki quality ka test mat samajhna.

### Documents tab

Title aur text paste karo. Backend text ko lagbhag 250-word overlapping chunks mein todta hai, har chunk ko Ollama se embed karta hai aur DocumentDB ke HNSW index mein store karta hai. Ek long document multiple chunks ban sakta hai.

### Ask AI tab (RAG)

RAG ka matlab **Retrieval-Augmented Generation** hai:

1. User ka question Ollama embedding model se vector banta hai.
2. DocumentDB HNSW sabse relevant stored chunks dhoondhta hai.
3. Question aur retrieved chunks ko prompt bana kar `llama3.2` ko bheja jaata hai.
4. Local LLM answer generate karta hai; UI answer ke saath retrieved chunks dikhata hai.

Isliye Ask AI chalane ke liye backend ke saath Ollama aur dono required models bhi ready hone chahiye. Documents tab mein pehle content insert karna best hai, taaki answer ko project documents ka context mil sake.

## 5. Search algorithms simple terms mein

### Brute Force

Har saved vector ke saath query ka distance calculate hota hai. Yeh exact baseline hai aur chhote datasets mein aasaan hai, par N vectors aur d dimensions ke liye roughly **O(N × d)** comparisons karta hai.

### KD-Tree

Space ko dimensions ke basis par binary partitions mein baantta hai. Search kuch branches skip kar sakta hai. Low-dimensional data mein achha ho sakta hai, lekin bahut high dimensions mein pruning kam effective hoti hai.

### HNSW

Vectors ko multi-layer neighbor graph mein organize karta hai. Search sparse upper layers se approximate neighborhood tak jaldi pahunchta hai, phir bottom layer par detail search karta hai. Aksar fast approximate nearest-neighbor search deta hai; iski speed/recall graph parameters aur data par depend karti hai.

## 6. Distance metrics

- **Cosine:** vectors ke beech angle/similarity dekhta hai. Text embeddings ke liye common choice hai. Is implementation ke result field mein distance aa sakta hai; kam distance ka matlab zyada close match.
- **Euclidean (L2):** straight-line distance. Scale/magnitude bhi result par asar daal sakti hai.
- **Manhattan (L1):** har dimension ka absolute difference jodta hai.

Metric values ko tabhi compare karo jab same metric aur same data use ho.

## 7. Setup aur run (Windows / PowerShell)

### Zaroori cheezein

- MSYS2 UCRT64 ka `g++` compiler
- Ollama
- Models: `nomic-embed-text` aur `llama3.2`

Git cloning tab zaroori hai jab repository pehle se local mein na ho. Is downloaded project folder mein pehle se source aur `db.exe` maujood hain.

### Pehli baar models download karna

```powershell
ollama pull nomic-embed-text
ollama pull llama3.2
```

### Backend compile karna

Project root mein PowerShell khol kar:

```powershell
g++ -std=c++17 -O2 main.cpp -o db.exe -lws2_32
```

### App chalana

1. Ollama desktop app ko khula rakho; agar Ollama service nahi chal rahi ho to alag terminal mein `ollama serve` chalao.
2. Project folder mein doosre terminal se `.\db.exe` chalao.
3. Browser mein `http://localhost:8080` kholo.
4. Health check ke liye `http://localhost:8080/status` kholo. JSON response backend aur Ollama ki availability dikhata hai.

## 8. Screenshot wala error kaise fix karein?

`Server error — is the backend running?` ka matlab browser `/doc/ask` tak nahi pahunch paya. Sabse pehle:

1. Project folder se `.\db.exe` chalao aur terminal mein `http://localhost:8080` server message dekho.
2. Agar port conflict ho, doosri running database server process band karo ya uske port ko clear karo.
3. `http://localhost:8080/status` kholo. `ollamaAvailable: true` hona chahiye.
4. Ollama offline ho to Ollama app start karo ya `ollama serve` chalao.
5. `ollama list` mein `nomic-embed-text` aur `llama3.2` verify karo. Missing ho to upar diye `ollama pull` commands chalao.
6. Documents tab mein title aur text add karo. Phir Ask AI mein us document ke baare mein sawal pucho.

Backend chal raha ho par browser abhi bhi connect na kare, to UI ko `http://localhost:8080` se hi open karo; purane/dusre server se serve hui cached HTML use na karo. Updated UI backend unavailable aur Ollama unavailable ke liye alag actionable message dikhati hai.

## 9. Important API routes

Base URL: `http://localhost:8080`

| Route | Kaam |
|---|---|
| `GET /items` | Demo vectors list karta hai |
| `GET /search?...` | Demo vectors ka nearest-neighbor search |
| `GET /benchmark?...` | Algorithms ka timing compare karta hai |
| `GET /hnsw-info` | HNSW layer information deta hai |
| `POST /doc/insert` | Document chunks embed karke index karta hai |
| `GET /doc/list` | Stored document chunks list karta hai |
| `POST /doc/search` | Question ke relevant document chunks retrieve karta hai |
| `POST /doc/ask` | Retrieval ke baad LLM answer deta hai |
| `GET /status` | Ollama aur database status deta hai |

## 10. Code files

- `main.cpp` — C++ algorithms, databases, Ollama HTTP client aur REST API.
- `httplib.h` — embedded single-header HTTP server/client library.
- `index.html` — UI, canvas visualization aur API calls.
- `README.md` — original setup aur API notes.
- `PROJECT_GUIDE_HINGLISH.md` — yeh Hinglish explanation aur interview prep.

## 11. Interview questions aur short answers

### Project / Vector DB

**1. Is project ka purpose kya hai?**  
Vector search ke core concepts ko C++ mein demonstrate karna: multiple nearest-neighbor algorithms compare karna aur local LLM ke saath document RAG chalana.

**2. Vector database aur relational database mein kya farq hai?**  
Relational DB structured fields aur exact predicates par focused hota hai. Vector DB numerical embeddings ki similarity ke basis par approximate ya exact nearest neighbors dhoondhta hai. Dono ek doosre ko replace karne ke bajay alag queries serve karte hain.

**3. Embedding kya hai?**  
Embedding model ka text ya item ko dense numerical vector mein map karna, jahan similar meaning wale items aam taur par vector space mein paas hote hain.

**4. Embedding dimension ka matlab?**  
Vector mein kitne numeric components hain. Is project ke demo vectors 16D hain; document embedding model apna alag dimension deta hai (README mein 768D bataya gaya hai).

**5. Demo search aur document search alag kyun hain?**  
Demo path 16D hand-authored vectors aur visualization/algorithm comparisons ke liye hai. RAG path Ollama ke real text embeddings aur alag DocumentDB index use karta hai.

### Algorithms / Metrics

**6. Brute Force ki complexity kya hai?**  
N stored vectors aur d dimensions par query ke liye roughly O(Nd), plus top-k selection. Yeh straightforward exact baseline deta hai.

**7. KD-Tree kaise search karta hai?**  
Space ko axis-aligned splits se partition karta hai. Query point ke paas wale branch se shuru karke doosri branch tabhi explore karta hai jab usmein closer result milne ka chance ho.

**8. KD-Tree high dimensions mein kyun slow ho sakta hai?**  
Dimensions badhne par bounding regions kam useful hoti hain, aur search ko zyada branches visit karni pad sakti hain. Isse Brute Force ke muqable ka faayda ghat jaata hai.

**9. HNSW kya hai?**  
Hierarchical Navigable Small World ek graph-based approximate nearest-neighbor index hai. Sparse upper layers long-range navigation deti hain aur base layer local candidates refine karti hai.

**10. HNSW approximate kyun hai?**  
Search limited candidates explore karta hai; zaroori nahi ki har point check ho. Isse speed badh sakti hai, par exact nearest neighbor miss ho sakta hai. Recall aur latency ke beech trade-off hota hai.

**11. Top-K ka kya role hai?**  
Query ke liye return hone wale nearest matches ki maximum sankhya. K badhane se zyada candidates milte hain aur downstream context bada ho sakta hai.

**12. Cosine aur Euclidean mein farq?**  
Cosine direction/angle compare karta hai; Euclidean straight-line magnitude-sensitive distance hai. Text embeddings mein cosine common hai, par correct metric model aur use-case ke normalization par depend karta hai.

### RAG / Ollama / Backend

**13. RAG ka full form aur flow batao.**  
Retrieval-Augmented Generation. Pehle query embedding banti hai, phir relevant chunks retrieve hote hain, unhe prompt mein jod kar LLM answer generate karta hai.

**14. Chunking kyun ki jaati hai?**  
Large document ko manageable passages mein todne ke liye, taaki retrieval chhote relevant spans la sake aur prompt mein poora document bharna na pade. Overlap chunk boundary par context preserve karta hai.

**15. `nomic-embed-text` aur `llama3.2` ke roles kya hain?**  
Pehla text ko embedding vector banata hai. Doosra prompt/context padh kar natural-language answer generate karta hai.

**16. Local LLM ka benefit aur cost?**  
Data local machine par process ho sakta hai aur API usage ki zaroorat nahi hoti. Lekin model download, RAM/compute aur response time ki requirements aati hain.

**17. Ollama chal raha hai par Ask AI fail ho raha ho to debug kaise karoge?**  
`/status` check karunga, model names `ollama list` se verify karunga, backend terminal/error aur port 8080 check karunga, phir document insertion/embedding aur `/doc/ask` request ko alag test karunga.

**18. REST API mein JSON kyun use kiya?**  
Browser aur C++ service ke beech lightweight, widely supported request/response format ke liye. `POST` document/question payload bhejta hai aur `GET` status/search/list jaise reads deta hai.

**19. In-memory database ki limitation kya hai?**  
Process restart hone par data loss ho sakta hai agar persistence layer nahi hai. Production version mein disk/WAL persistence, recovery, backup aur schema/versioning design karni hogi.

**20. Production mein kya improve karoge?**  
Persistent storage, model/error-specific HTTP status, input validation, auth, concurrency/load testing, index tuning, evaluation dataset, retrieval citations, configurable model/dimensions aur observability add karunga.

**21. Search algorithm ko fairly benchmark kaise karoge?**  
Same dataset/query/metric/K ke saath warm-up ke baad multiple runs karunga; average/p95 latency aur approximate algorithm ka recall exact Brute Force baseline ke against report karunga. Sirf ek timing run se conclusion nahi nikalunga.

**22. PCA scatter plot kya dikhata hai?**  
High-dimensional demo vectors ko do axes par project karke rough visual overview deta hai. 2D projection information lose karti hai, isliye plot exact similarity ya RAG embedding quality ka proof nahi hota.

## 12. Demo ke waqt bolne ke liye 30-second summary

“Maine C++ mein ek educational vector database banaya hai jisme Brute Force, KD-Tree aur HNSW nearest-neighbor search compare hote hain. Demo mode 16D vectors ko visualize karta hai, jabki document mode Ollama se text embeddings banata hai. Ask AI mein question embedding se relevant document chunks retrieve hote hain, aur local llama3.2 model un chunks aur question se answer generate karta hai. Frontend simple REST API se C++ backend ko call karta hai.”


