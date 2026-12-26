# Technical Decisions

## 1. Backend Framework
**Decision:** FastAPI

**Reason:** Provides structured API development, validation, asynchronous support and automatic API documentation.

## 2. Database
**Decision:** PostgreSQL

**Reason:** Suitable for relational academic data, scheduling constraints and transactional operations.

## 3. Scheduling Engine
**Decision:** Google OR-Tools

**Reason:** Supports constraint programming and optimisation for complex timetable allocation problems.

## 4. Frontend
**Decision:** React with TypeScript

**Reason:** Provides a maintainable component-based frontend with type safety.

## 5. Architecture
**Decision:** Modular monolith initially.

**Reason:** Keeps initial development manageable while maintaining clear separation between application modules.

## 6. Machine Learning
**Decision:** Scikit-learn

**Reason:** Will initially support complaint classification and related-issue detection. Predictive capabilities will depend on validated data availability.
