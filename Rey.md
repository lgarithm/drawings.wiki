Rey
======
A distributive ray tracing engine.

## Usage
### build
```
./configure && make
```

### run all demos
```
./ci.sh
```

### command
```
./build/demo/render/a.out -h
```

### server
```
# run worker
./script/worker.sh

# run master
./script/master.sh <worker addrs>
```

## Syntax (draft)
### BNF
```
SCALAR ::= double
RATIO ::= double
DIR ::= (SCALAR, SCALAR, SCALAR)
POS ::= (SCALAR, SCALAR, SCALAR)
CAMERA ::= (POS, POS, DIR)
COLOR ::= (RATIO, RATIO, RATIO)
LIGHT ::= (POS, COLOR)
MATERIAL ::= (COLOR, COLOR, INT, RATIO)
SIMPLE_MODEL ::= <simple-model-name>(...) @ MATERIAL
BUILTIN_MODEL ::= <builtin-model-name>(...)
<simple-model-name> ::= sphere | plane | ellipsoid | cylinder | cone
<builtin-model-name> ::= bb8 | r2d2
```

### program
```
+c camera((px, py, pz), (fx, fy, fz), (ux, uy, uz))
+l light((x, y, z), (r, g, b))
+m sphere(size, (x, y, z))
+m sphere(size, (x, y, z)) @ dc(r,g,b), sc(r,g,b), rh=a, rf=b
+m plane((nx, ny, nz), (ox, oy, oz))
+m ellipsoid(a, b, c, (ox, oy, oz), (X, Y, Z))
+m cylinder()
+m cone
+m bb8(size)
+m r2d2(r, h)
+w <world>
```

---
Made Ge Force be with you.
