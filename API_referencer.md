```mermaid
flowchart TD
    A[API Lag - FilmFrame.Api] --> B[Application Lag - FilmFrame.Application]
    B --> C[Domain Lag - FilmFrame.Domain]
    D --> C
    E[Unit Tests - FilmFrame.Tests] --> B
    E --> C

