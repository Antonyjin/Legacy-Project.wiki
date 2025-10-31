# ADR-009: Python Proxy Framework Selection (Flask vs FastAPI)

**Date**: 2025-10-31
**Status**: Accepted
**Owner**: Project Team
**Supersedes**: None

## Context

The project requires a Python proxy server to:
1. **Proxy requests** between frontend and OCaml GeneWeb backend (`gwd` and `gwsetup`)
2. **Rewrite URLs** in HTML content (e.g., `/admin/gwsetup` prefix for admin routes)
3. **Handle both GET and POST** requests with form data and file uploads
4. **Preserve GeneWeb's query string format** (semicolon-separated: `lang=en;v=list.htm`)
5. **Rewrite redirects** to go through the proxy instead of directly to backend

### Requirements
- Handle HTTP proxying (I/O-bound operations)
- Support concurrent requests
- Simple to maintain and debug
- Must work within existing Docker containerization
- Need to preserve query strings exactly (GeneWeb uses semicolons, not ampersands)

### Constraints
- **Legacy compatibility**: Must work with existing GeneWeb OCaml backend
- **Time constraints**: Need working solution quickly
- **Team familiarity**: Team has more experience with Flask
- **Integration**: Must integrate with existing `python_app` structure
- **Deployment**: Running in Docker with threading model acceptable

## Decision

We chose **Flask** over FastAPI for the Python proxy server.

### Rationale

1. **Simplicity and Familiarity**
   - Team has existing Flask knowledge and patterns
   - Simpler mental model (synchronous, straightforward request/response)
   - Easier debugging and maintenance for team members

2. **Adequate Performance**
   - Current load is moderate (not high-traffic production scale)
   - Threading model (`threaded=True`) sufficient for proxy workload
   - GeneWeb backend is the bottleneck, not the proxy

3. **Lower Migration Risk**
   - Can leverage existing `requests` library (synchronous)
   - No need to rewrite existing code patterns
   - Faster to implement and validate

4. **Sufficient for Use Case**
   - Proxy workload is primarily I/O-bound but not at extreme scale
   - URL rewriting and response processing are CPU-light operations
   - Flask's threading handles concurrent requests adequately

5. **Ecosystem Compatibility**
   - Works seamlessly with existing `requests` library
   - No async/await learning curve for team
   - Simpler deployment and monitoring

## Consequences

### Positive ✅
- **Quick implementation**: Working proxy deployed rapidly
- **Team familiarity**: Easier maintenance and debugging
- **Stable ecosystem**: Flask is mature and well-documented
- **Simple debugging**: Synchronous code is easier to trace
- **Sufficient performance**: Handles current load without issues
- **Easy integration**: Fits existing `python_app` structure seamlessly

### Trade-offs ⚠️
- **Not optimal for I/O-bound tasks**: Threading model less efficient than async for many concurrent requests
- **Limited scalability**: May need refactoring if traffic scales significantly
- **Thread overhead**: Each request creates a thread (memory cost)
- **No async benefits**: Can't leverage async/await for concurrent backend calls
- **Potential bottleneck**: If proxy needs to handle 100+ concurrent requests, Flask may struggle

### Follow-ups 📝
- Monitor proxy performance under load
- Consider FastAPI migration if concurrent request count exceeds 50+ sustained
- Document proxy architecture in `docs/PYTHON_PROXY_SERVER.md`
- Track performance metrics in deployment monitoring

## Safeguards / Acceptance Criteria

### Performance Threshold
- ✅ **Current load**: Handles 10-20 concurrent requests without degradation
- ✅ **Response time**: Proxy overhead < 50ms per request
- ✅ **Memory**: Thread overhead acceptable for current scale
- ⚠️ **Future**: If sustained load > 50 concurrent requests, consider FastAPI migration

### Functional Requirements
- ✅ **GET requests**: All routes proxy correctly
- ✅ **POST requests**: Form data forwarded to backend
- ✅ **File uploads**: Handled correctly
- ✅ **Query strings**: Semicolon format preserved (`lang=en;v=list.htm`)
- ✅ **URL rewriting**: HTML links rewritten with `/admin` prefix
- ✅ **Redirects**: Location headers rewritten to go through proxy

### Rollback Plan
- ✅ **Simple structure**: Can be replaced with FastAPI if needed
- ✅ **Isolated component**: Proxy is separate from core GeneWeb logic
- ✅ **Feature flag**: Could add framework toggle if needed

### Security/Privacy Impact
- ✅ **No change**: Proxy only forwards requests, no data storage
- ✅ **Input validation**: Query strings validated before forwarding
- ✅ **HTTP headers**: Properly forwarded and rewritten

## Alternatives Considered

### 1. FastAPI (Async Framework) ⚠️
**Pros:**
- ✅ **Superior for I/O-bound tasks**: Async/await model ideal for HTTP proxying
- ✅ **Better performance**: Can handle 100+ concurrent requests efficiently
- ✅ **Modern Python**: Type hints, validation, automatic OpenAPI docs
- ✅ **Scalability**: Better for high-traffic scenarios
- ✅ **Future-proof**: Modern best practices

**Cons:**
- ❌ **Learning curve**: Team would need to learn async/await patterns
- ❌ **Migration effort**: Would need to rewrite existing code
- ❌ **Ecosystem change**: Need `httpx` instead of `requests`, async context managers
- ❌ **Complexity**: More complex debugging (async stack traces, concurrency issues)
- ❌ **Time cost**: Would delay deployment by 1-2 days

**Decision**: ❌ **Rejected** - Over-engineering for current needs. Better choice if starting fresh or scaling significantly.

### 2. Flask with async extensions (Quart/Flask-Async) ⚠️
**Pros:**
- ✅ **Familiar Flask API**: Same route decorators and patterns
- ✅ **Async support**: Can use async/await where needed

**Cons:**
- ❌ **Compatibility**: Not all Flask extensions work with async
- ❌ **Complexity**: Mix of sync/async patterns confusing
- ❌ **Migration effort**: Still need async rewrite
- ❌ **Limited benefit**: Not enough gain for added complexity

**Decision**: ❌ **Rejected** - Worst of both worlds (complexity without full benefits).

### 3. Django ⚠️
**Pros:**
- ✅ **Full-featured**: Admin panel, ORM, authentication built-in

**Cons:**
- ❌ **Overkill**: Too heavyweight for simple proxy
- ❌ **Complexity**: Full framework for minimal needs
- ❌ **Performance**: Heavier than Flask/FastAPI
- ❌ **Migration effort**: Significant rewrite required

**Decision**: ❌ **Rejected** - Completely overkill for proxy use case.

### 4. Tornado/Starlette (Low-level async) ⚠️
**Pros:**
- ✅ **High performance**: Very efficient async frameworks

**Cons:**
- ❌ **Low-level**: More boilerplate code required
- ❌ **Less familiar**: Team has no experience
- ❌ **Minimal ecosystem**: Fewer extensions/helpers

**Decision**: ❌ **Rejected** - Too low-level, not worth the complexity.

### 5. Flask (Selected) ✅
**Pros:**
- ✅ **Familiar**: Team knows Flask
- ✅ **Simple**: Straightforward synchronous model
- ✅ **Fast to implement**: Working solution in hours
- ✅ **Sufficient**: Handles current load adequately
- ✅ **Easy debugging**: Synchronous code easier to trace
- ✅ **Ecosystem**: Works with `requests` library seamlessly

**Cons:**
- ⚠️ **Threading model**: Less efficient for many concurrent requests
- ⚠️ **Future scaling**: May need migration if traffic grows significantly

**Decision**: ✅ **Selected** - Best fit for current requirements and constraints.

## When to Revisit This Decision

Consider migrating to **FastAPI** if:
- Concurrent request load consistently exceeds 50+ requests
- Proxy becomes a performance bottleneck
- Team gains async/await expertise
- Need for automatic API documentation (OpenAPI)
- Project timeline allows for migration effort (1-2 days)

**Threshold for migration**: If monitoring shows:
- Average response time > 100ms (proxy overhead)
- Request queue depth consistently > 20
- Memory usage per request > 10MB
- CPU bottleneck in proxy (not backend)

## Links

- **ADR Index**: [[06-Governance-ADR-Index]]
- **Related ADRs**: 
  - [[06-Governance-ADR-004-Python-Testing]] - Testing strategy for Python components
  - [[06-Governance-ADR-Intro-Python]] - Python introduction via Strangler Pattern
- **Proxy Documentation**: `docs/PYTHON_PROXY_SERVER.md`
- **Implementation**: `python_app/app.py`
- **OCaml Bridge**: `python_app/ocaml_bridge.py`

---

**Decision Date**: October 31, 2025  
**Review Date**: Q1 2026 (or when concurrent load exceeds 50 requests)

