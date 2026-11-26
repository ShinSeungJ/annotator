# Keypoint Annotator

A powerful web-based video annotation tool for creating keypoint and bounding box annotations with automatic video format conversion.

## Features

### 🎬 Automatic Video Conversion
- **Universal Format Support**: Load videos in any format (AVI, MOV, MKV, WMV, FLV, etc.)
- **Automatic MP4 H.264 Conversion**: Unsupported formats are automatically converted to web-compatible MP4 H.264 using FFmpeg.wasm
- **Client-Side Processing**: All conversion happens in your browser - no server required
- **Progress Tracking**: Real-time conversion progress with estimated completion time
- **Quality Preservation**: Optimized conversion settings maintain video quality while ensuring compatibility

### 📹 Video Processing
- Extract frames from videos with configurable stride or random sampling
- Support for both image sequences and video files
- Frame-by-frame navigation with keyboard shortcuts

### 🎯 Annotation Tools
- **Keypoint Annotation**: Create skeletal annotations with customizable keypoint configurations
- **Bounding Box Annotation**: Draw and resize bounding boxes
- **Multi-Animal Mode**: Annotate multiple subjects in the same frame with unique IDs
- **Configurable Skeletons**: Built-in presets (AVATAR, MABe22) plus custom keypoint configurations

### 💾 Data Management
- **YOLO Format Export**: Export annotations in YOLO format with automatic ID validation
- **Annotation Loading**: Load existing YOLO annotations with automatic format detection
- **Undo/Redo**: Full undo/redo support for all annotation operations
- **ID Consistency**: Automatic validation of skeleton and bounding box ID matching

## Video Format Support

### Supported Input Formats
- **Directly Supported**: MP4, WebM, OGG
- **Auto-Converted**: AVI, MOV, MKV, WMV, FLV, ASF, RM, RMVB, 3GP, F4V, and more

### Conversion Process
1. Upload any video format
2. Tool automatically detects if conversion is needed
3. User confirms conversion with estimated time and file size
4. FFmpeg.wasm converts video to MP4 H.264 in the browser
5. Converted video is used for frame extraction and annotation

### Conversion Settings
- **Video Codec**: H.264 (libx264)
- **Audio Codec**: AAC
- **Quality**: CRF 23 (high quality)
- **Pixel Format**: YUV420P (maximum compatibility)
- **Optimization**: Fast preset with web streaming support

## Getting Started

1. **Load Video**: Click "Video" and select any video file
2. **Auto-Conversion**: If needed, confirm automatic conversion to MP4 H.264
3. **Frame Extraction**: Choose stride or random sampling method
4. **Annotation**: Use keypoint (1) or bbox (2) modes to annotate
5. **Export**: Export annotations in YOLO format

## Keyboard Shortcuts

- **1**: Switch to keypoint annotation mode
- **2**: Switch to bounding box annotation mode  
- **3**: Switch to default mode
- **4**: Toggle keypoint labels visibility
- **Ctrl+Z**: Undo
- **Ctrl+Y / Ctrl+Shift+Z**: Redo
- **ESC**: Cancel current operation or close modals

## Development

Built with React + Vite for fast development and modern browser support.

### Key Dependencies
- **@ffmpeg/ffmpeg**: Client-side video conversion
- **jszip**: Archive creation for exports
- **react**: UI framework

### Running Locally
```bash
npm install
npm run dev
```

## Technical Notes

### FFmpeg.wasm Performance
- First-time FFmpeg loading: ~10-15 seconds
- Conversion speed: ~1MB/second (varies by hardware)
- Memory usage: Requires sufficient RAM for video processing
- Browser compatibility: Modern browsers with WebAssembly support

### Browser Requirements
- WebAssembly support (all modern browsers)
- File API support
- Canvas 2D context
- Sufficient memory for video processing (4GB+ recommended for large files)
