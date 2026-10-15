<html>
<body>
<!--StartFragment--><html contenteditable="false"><head><style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style></head><tbody contenteditable="false"><tr><td style="vertical-align:top"><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px">
Layer | Function | Scope | Effective States | Manipulated Variables (MVs) | Target Response Time | Primary Technology
-- | -- | -- | -- | -- | -- | --
Local actuator stabilization and bandwidth shaping | Single actuator / decoupled DOF | 1-10 | 1 | 10-100 µs | PID, Loop Shaping, H∞
Constraint handling and optimization of a single 6-DOF platform | 1 AVIS Platform | 12 | 8 | 0.1-1 ms | Linear MPC / NMPC
Coordination of 10 platforms within one observer station | 10 Platforms | 60-120 | 20-40 | 1-10 ms | MPC / NMPC
Coordination between observer stations | 3 Observer Stations | 20-40 | 6-12 | 10-100 ms | MPC
Long-horizon optimization and feedforward disturbance mitigation | Complete ET Infrastructure | 50-150 | 10-50 | 100 ms - 1 s | Distributed MPC
Future acceleration of the most demanding optimization problems | Observer MPC / Observatory MPC | 60-120 | 20-40 | <1 ms (target) | Quantum Optimization

</div></td></tr><tr></tr></tbody></html><!--EndFragment-->
</body>
</html>