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
### script
```
#!/usr/bin/env x-rey -f
!!
!! comment
!!

!! 
-a 60
-c front(30)
-d 2kf
-n 6
-o output.bmp
-p

!! lights
-l light((0,0,50), (0.1, 0.1, 0.1))
-l light((-20,20,0), (0.1, 0.1, 0.1))
-l light((20,20,0), (0.1, 0.1, 0.1))
-l light((-20,-20,0), (0.1, 0.1, 0.1))
-l light((20,-20,0), (0.1, 0.1, 0.1))

!! models
-m plane((0,0,-10), (0,0,1)) @ dc(yellow)
-m plane((-25, 0, 0), (1, 0, 0)) @ 
-m plane((25, 0, 0), (-1, 0, 0)) @ 
-m sphere(3, (0, 0, -10)) @ dc(blue)
-m sphere(3, (-9, 0, -10)) @ dc(blue)
-m sphere(3, (9, 0, -10)) @ dc(blue
-m sphere(3, (0, -9, -10)) @ dc(blue)
-m sphere(3, (0, 9, -10)) @ dc(blue)
-m sphere(3, (0, 0, 0)) @ dc(green), rf=1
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
