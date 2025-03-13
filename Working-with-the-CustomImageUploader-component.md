# CustomImageUploader Component

A flexible and user-friendly image upload component for WordPress block editor with built-in size recommendations and validation.

## Features

- Easy image selection, replacement, and removal
- Support for recommended or required image dimensions
- Visual feedback for undersized images
- Automatic size selection based on preferences
- Seamless integration with WordPress media library

## Installation

The component is part of the Multi-Block Mayhem plugin and is available in the `src/supports` directory.

## Usage

Import the component in your block's `edit.js` file:

```jsx
import { CustomImageUploader } from '../../../supports/CustomImageUploader';
```

Add it to your block's edit component:

```jsx
<CustomImageUploader
    imageUrl={attributes.imageUrl}
    setAttributes={setAttributes}
    imageSize="large"
    minWidth={600}
    minHeight={450}
    attributes={attributes}
    force
/>
```

## Props

| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `imageUrl` | string | Yes | - | The current image URL stored in block attributes |
| `setAttributes` | function | Yes | - | WordPress block editor's setAttributes function |
| `imageSize` | string | No | - | Preferred image size ('thumbnail', 'medium', 'large', etc.) |
| `minWidth` | number | No | - | Minimum recommended width in pixels |
| `minHeight` | number | No | - | Minimum recommended height in pixels |
| `attributes` | object | Yes | - | Block attributes object containing imageWidth, imageHeight, and mediaId |
| `force` | boolean | No | false | When true, enforces size requirements and prevents undersized images |

## Required Block Attributes

For this component to work properly, your block must have these attributes defined in `block.json`:

```json
"attributes": {
    "imageUrl": {
        "type": "string",
        "default": ""
    },
    "mediaId": {
        "type": "number",
        "default": null
    },
    "imageWidth": {
        "type": "number",
        "default": null
    },
    "imageHeight": {
        "type": "number",
        "default": null
    }
}
```

## Examples

### Basic Usage

```jsx
<CustomImageUploader
    imageUrl={attributes.imageUrl}
    setAttributes={setAttributes}
    attributes={attributes}
/>
```

### With Size Recommendations

```jsx
<CustomImageUploader
    imageUrl={attributes.imageUrl}
    setAttributes={setAttributes}
    imageSize="medium"
    minWidth={600}
    minHeight={450}
    attributes={attributes}
/>
```

### With Required Dimensions

```jsx
<CustomImageUploader
    imageUrl={attributes.imageUrl}
    setAttributes={setAttributes}
    imageSize="large"
    minWidth={1024}
    minHeight={768}
    attributes={attributes}
    force={true}
/>
```

### Dynamic Size Requirements

```jsx
<CustomImageUploader
    imageUrl={attributes.imageUrl}
    setAttributes={setAttributes}
    imageSize={columnSpan === 1 ? "medium" : "large"}
    minWidth={columnSpan === 1 ? 600 : 1024}
    minHeight={columnSpan === 1 ? 450 : 768}
    attributes={attributes}
/>
```

## How It Works

1. The component displays upload/replace/remove buttons for image management
2. When an image is selected, it:
   - Attempts to use the specified `imageSize`
   - Falls back to alternative sizes if the specified size isn't available
   - Checks dimensions against minimum requirements
   - Updates block attributes with image details
3. If an image doesn't meet size requirements:
   - In non-force mode: Shows a warning but allows the image
   - In force mode: Prevents selection of undersized images

## Styling

The component includes basic styling for notices and buttons. You can customize the appearance by targeting these CSS classes:

- `.mbm-image-uploader` - The main container
- `.mbm-image-warning` - The warning notice for undersized images
- `.mbm-size-notice` - The size recommendation notice
- `.mbm-image-controls` - The button group for image actions

## Best Practices

1. **Always provide the full attributes object** - The component needs access to imageWidth, imageHeight, and mediaId
2. **Set appropriate size requirements** - Consider the context where the image will be displayed
3. **Use the force option sparingly** - Only require specific dimensions when absolutely necessary
4. **Specify an imageSize** - This helps optimize image loading and performance

## Troubleshooting

- **Image dimensions not updating**: Ensure your block has the required attributes defined
- **Warning not showing**: Check that minWidth and/or minHeight are properly set
- **Image not loading**: Verify that the WordPress media library is functioning correctly

## Real-World Example

From the Image Collage Item block:

```jsx
<CustomImageUploader
    imageUrl={imageUrl}
    setAttributes={setAttributes}
    imageSize={columnSpan === 1 ? 'medium' : 'large'}
    minWidth={columnSpan === 1 ? 600 : 1024}
    minHeight={columnSpan === 1 ? 450 : 768}
    attributes={attributes}
/>
```

This example dynamically adjusts size requirements based on how many columns the image spans in a collage layout.
