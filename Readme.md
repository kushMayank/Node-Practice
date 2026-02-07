what is nest Js->

“Angular-style architecture for backend, on top of Express/Fastify.”

NestJS has 4 pillars:
	1.	Module → boundary / feature box
	2.	Controller → handles request/response
	3.	Service → business logic
	4.	Provider → injectable dependency
Everything revolves around Dependency Injection (DI).


🔁 Request Flow (Burn This Into Brain)
Request
 → Middleware
 → Guard
 → Interceptor (before)
 → Pipe
 → Controller
 → Service
 → Interceptor (after)
 → Response