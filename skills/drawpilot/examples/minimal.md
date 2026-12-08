<!-- Generated from conformance/cases/minimal.ga by bin/rails plugin:build. Edit the source, not this copy. -->
# Minimal

An example of DrawPilot diagram source (`.ga`).

```ga
diagram "Minimal" grid 5x2

node a app "Frontend" 0,0
node b service "API" 2,0
node c db "Database" 4,0

a -> b "REST"
b -> c "SQL"
```
