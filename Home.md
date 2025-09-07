# Welcome to Monstra Wiki

Monstra is a high-performance Swift framework for task execution, memory caching, and data management with intelligent execution merging, TTL caching, and retry logic.

## 📖 Quick Navigation

### Getting Started
- [Installation Guide](Installation-Guide)
- [Quick Start Tutorial](Quick-Start-Tutorial)
- [Basic Examples](Basic-Examples)

### Components
- [MonoTask Guide](MonoTask-Guide)
- [MemoryCache Guide](MemoryCache-Guide)
- [KVLightTasksManager Guide](KVLightTasksManager-Guide)
- [KVHeavyTasksManager Guide](KVHeavyTasksManager-Guide)

### Advanced Topics
- [Performance Optimization](Performance-Optimization)
- [Thread Safety](Thread-Safety)
- [Error Handling](Error-Handling)
- [Best Practices](Best-Practices)

### Community
- [Contributing](Contributing)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
- [Migration Guides](Migration-Guides)

## 🔗 External Links
- [API Documentation](https://yangchenlarkin.github.io/Monstra/)
- [GitHub Repository](https://github.com/yangchenlarkin/Monstra)
- [Issues & Bug Reports](https://github.com/yangchenlarkin/Monstra/issues)
- [Releases](https://github.com/yangchenlarkin/Monstra/releases)

## 🚀 Latest Release

**v0.1.0** - First Minor Release (Latest)
- Comprehensive documentation and community readiness
- Enhanced CI/CD with parallel test execution
- Professional release workflow
- Swift Package Index submission
- [View Release Notes](https://github.com/yangchenlarkin/Monstra/releases/tag/v0.1.0)

## 📦 Quick Installation

### Swift Package Manager
```swift
.package(url: "https://github.com/yangchenlarkin/Monstra.git", from: "0.1.0")
```

### CocoaPods
```ruby
pod 'Monstra', '~> 0.1.0'
```

## 🎯 Key Features

### 🔄 MonoTask - Execution Merging
- Multiple concurrent requests merged into single execution
- TTL-based result caching with automatic expiration
- Advanced retry strategies (exponential backoff, fixed intervals)
- Thread-safe execution with semaphores

### 💾 MemoryCache - High-Performance Caching
- TTL and priority-based eviction strategies
- Avalanche protection with TTL randomization
- Memory usage limits and statistics
- Null element caching support

### ⚡ Task Managers - Coordinated Execution
- **KVLightTasksManager**: Batch processing with peak shaving
- **KVHeavyTasksManager**: Resource-intensive tasks with progress tracking
- Priority-based scheduling (LIFO/FIFO strategies)
- Configurable concurrency limits

## 🛡️ Protection Mechanisms

- **Cache Stampede Prevention**: TTL randomization distributes load
- **Avalanche Protection**: Intelligent priority-based eviction
- **Breakdown Protection**: Null value caching prevents repeated queries
- **Execution Deduplication**: Automatic merging of concurrent requests

## 📊 Platform Support

- **iOS**: 13.0+
- **macOS**: 10.15+
- **tvOS**: 13.0+
- **watchOS**: 6.0+
- **Swift**: 5.5+

## 🏆 Quality Assurance

- ✅ **99%+ Test Coverage**: Comprehensive test suite
- ✅ **Zero Dependencies**: Only uses Foundation framework
- ✅ **Cross-Platform**: Full Apple ecosystem support
- ✅ **Thread-Safe**: All components fully thread-safe
- ✅ **Performance Tested**: Benchmarked for production use

## 🌟 Community

### Getting Help
- 📖 **Documentation**: Start with our [Quick Start Tutorial](Quick-Start-Tutorial)
- ❓ **Questions**: Check the [FAQ](FAQ) or [Troubleshooting](Troubleshooting) guides
- 🐛 **Bug Reports**: Use our [GitHub Issues](https://github.com/yangchenlarkin/Monstra/issues)
- 💬 **Discussions**: Join [GitHub Discussions](https://github.com/yangchenlarkin/Monstra/discussions)

### Contributing
- 🤝 **Contributing**: Read our [Contributing Guide](Contributing)
- 🔒 **Security**: Review our [Security Policy](https://github.com/yangchenlarkin/Monstra/security/policy)
- 📋 **Code of Conduct**: Follow our [Community Guidelines](https://github.com/yangchenlarkin/Monstra/blob/main/CODE_OF_CONDUCT.md)

## 🎉 What's New in v0.1.0

### Major Milestone: First Minor Release
- **Comprehensive Documentation**: Complete API documentation with Jazzy
- **Security Policy**: Added vulnerability reporting guidelines
- **CI/CD Optimization**: Split test coverage across parallel jobs for reliability
- **Community Ready**: Swift Package Index submission and awesome-swift PR
- **Professional Workflow**: Complete release process with comprehensive checklists

### Enhanced Features
- **Cross-Platform Support**: Verified iOS, macOS, tvOS, watchOS compatibility
- **Performance Optimizations**: Improved task execution and memory management
- **Test Coverage**: Maintained 99%+ coverage with improved reliability
- **Documentation**: Comprehensive examples and usage guides

## 🔄 Quick Examples

### MonoTask Example
```swift
import Monstra

let userTask = MonoTask<User> { callback in
    APIClient.fetchCurrentUser { result in
        callback(result)
    }
}

// Multiple calls merge into one execution
userTask.execute { result in
    // Handle result
}
```

### MemoryCache Example
```swift
let cache = MemoryCache<String, UIImage>(
    configuration: .init(
        defaultTTL: 3600.0, // 1 hour
        memoryUsageLimitation: .init(
            capacity: 1000,
            memory: 100 * 1024 * 1024 // 100MB
        )
    )
)

cache.set(element: image, for: "user-avatar")
let cachedImage = cache.getElement(for: "user-avatar")
```

## 📚 Learning Path

1. **Start Here**: [Installation Guide](Installation-Guide) → [Quick Start Tutorial](Quick-Start-Tutorial)
2. **Core Components**: [MonoTask Guide](MonoTask-Guide) → [MemoryCache Guide](MemoryCache-Guide)
3. **Advanced Usage**: [Performance Optimization](Performance-Optimization) → [Best Practices](Best-Practices)
4. **Get Help**: [FAQ](FAQ) → [Troubleshooting](Troubleshooting)

---

**Made with ❤️ for the Swift community**

*Last updated: January 27, 2025 - v0.1.0*