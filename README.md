# Collage Studio

A Java desktop application for creating digital collages with images, freehand drawings, colour palettes, and multiple layers.

Built collaboratively by a student development team, Collage Studio brings common editing tools into one workspace for composing and refining visual designs.

## Features

- **Freehand drawing:** Create drawings using custom strokes.
- **Image import:** Add images to a collage.
- **Layer management:** Organize visual elements across multiple layers.
- **Colour palettes:** Select and manage colours for drawing.
- **Undo and redo:** Revert and reapply supported editing actions.
- **Project persistence:** Save projects and reopen them for further editing.
- **Image search:** Find images through the Unsplash API.

## Technology

- **Language:** Java
- **Desktop interface:** Java Swing
- **External APIs:** Unsplash API and The Color API
- **Version control:** Git and GitHub

## Architecture

The application separates core entities, application use cases, interface adapters, and the desktop interface.

Controllers pass user actions to interactors, while presenters prepare results for the interface. This separation helps keep editing logic independent of UI components.

Undo and redo use command objects and an edit history to track supported changes.
